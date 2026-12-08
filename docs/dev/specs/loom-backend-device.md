# Loom Backend Device

`loom_args` can name one GPU. `loom::build_server_argv()` puts that GPU in the single `--device` flag it already emits, and keeps the bundle query when the override does not supply one.

## Current Behavior

`loom::build_server_argv()` in `src/cpp/server/backends/loom/loom_bundle.cpp` always emits one device flag, then appends `loom_args` unchanged:

```text
--device=amdgpu://<bundle query> … <every loom_args token>
```

The bundle query is the text after `?` in the quick-start `device` field (`QuickStart::device_query`). An empty query produces `--device=amdgpu://`. A recorded query produces `--device=amdgpu://?completion_spin_ns=…`. The ordinal in that recorded field is discarded before this function runs.

`--device` is an `IREE_FLAG_LIST` in hrx-system (`runtime/src/iree/tooling/device_flags.c`). loom-serve requires exactly one URI and rejects a second with `multiple devices require named entries in --devices=path.json`. `--devices` is reserved in `reserved_custom_arg_flags()`, so Backend args cannot point loom-serve at a machine file either.

`test/cpp/test_loom_contract.cpp` currently expects both flags and treats the second as the winner. That does not match loom-serve.

`loom::LoomServer::load()` passes the same `loom_args` string to `loom::serve_args()` and `loom::build_server_argv()`. Recipe options are stored per catalog model, so two models that share a checkpoint can store different `loom_args`.

## Required Behavior

Backend args supply at most one device override. The forms are `--device=N`, `--device N`, `--device=<uri>`, and `--device <uri>`.

| Backend args | Bundle query | Emitted flag |
|---|---|---|
| absent | empty | `--device=amdgpu://` |
| absent | `completion_spin_ns=123` | `--device=amdgpu://?completion_spin_ns=123` |
| `--device=2` | `completion_spin_ns=123` | `--device=amdgpu://2?completion_spin_ns=123` |
| `--device rdna://1` | `completion_spin_ns=123` | `--device=rdna://1?completion_spin_ns=123` |
| `--device=amdgpu://2?queue_count=1` | `completion_spin_ns=123` | `--device=amdgpu://2?queue_count=1` |

A bare ordinal is decimal digits and selects the `amdgpu` scheme. On a machine whose GPUs are all RDNA, `amdgpu://N` and `rdna://N` name the same card. A URI that already contains `?` is copied as written, and the bundle query is not appended.

Every other `loom_args` token stays after the serve flags, in order. `--memory_bytes` still drops a recorded `--pool_backing` and `--memory_bytes` inside `loom::serve_args()`.

`loom::build_server_argv()` throws `std::invalid_argument` when the override is any of the following:

- A second `--device`, in either spelling.
- An empty value (`--device=` or `--device` with no following value).
- A value that is neither a decimal ordinal nor an allowed URI.
- A URI whose scheme is not lowercase letters and digits, whose first character is not a letter, or whose path or query contains a character outside the allowlist below. `..` is rejected.

The path allowlist is letters, digits, `_`, `.`, `:`, `-`, and `/`. The query allowlist is letters, digits, `_`, `=`, and `&`. The `?` that separates them is structural and is not part of either allowlist.

Reserved flags stay rejected: `--flagfile`, `--model`, `--listen`, `--devices`, `--preset`. `--device` stays out of that set.

## Implementation

The change is local to `loom::build_server_argv()`. Leave `loom::serve_args()`, `loom::LoomServer::load()`, and `reserved_custom_arg_flags()` as they are.

Add these helpers in the anonymous namespace of `src/cpp/server/backends/loom/loom_bundle.cpp`, next to `build_server_argv`. The includes already present (`<algorithm>`, `<cctype>`, `<cstring>`, `<stdexcept>`) are sufficient.

```cpp
// Pull at most one --device out of Backend args. loom-serve collects every
// --device into a list and rejects a count other than one, so the override
// replaces the generated flag instead of following it.
std::string take_device_override(std::vector<std::string>& tokens) {
    std::string value;
    int seen = 0;
    std::vector<std::string> kept;
    for (std::size_t i = 0; i < tokens.size(); ++i) {
        const std::string& token = tokens[i];
        if (token == "--device") {
            if (i + 1 >= tokens.size() || tokens[i + 1].empty() || tokens[i + 1][0] == '-') {
                throw std::invalid_argument("Loom --device needs an ordinal or a device URI");
            }
            value = tokens[++i];
            ++seen;
            continue;
        }
        if (starts_with(token, "--device=")) {
            value = token.substr(std::strlen("--device="));
            if (value.empty()) {
                throw std::invalid_argument("Loom --device needs an ordinal or a device URI");
            }
            ++seen;
            continue;
        }
        kept.push_back(token);
    }
    if (seen > 1) throw std::invalid_argument("Loom accepts one --device");
    tokens.swap(kept);
    return value;
}

bool device_uri_allowed(const std::string& uri) {
    const auto scheme_end = uri.find("://");
    if (scheme_end == std::string::npos || scheme_end == 0) return false;
    if (!std::islower(static_cast<unsigned char>(uri[0]))) return false;
    for (std::size_t i = 0; i < scheme_end; ++i) {
        const unsigned char c = static_cast<unsigned char>(uri[i]);
        if (!std::islower(c) && !std::isdigit(c)) return false;
    }
    const auto query = uri.find('?', scheme_end + 3);
    const auto path_end = query == std::string::npos ? uri.size() : query;
    auto allowed = [](unsigned char c, bool in_query) {
        return std::isalnum(c) || c == '_' ||
               (in_query ? (c == '=' || c == '&') : (c == '.' || c == ':' || c == '-' || c == '/'));
    };
    for (std::size_t i = scheme_end + 3; i < uri.size(); ++i) {
        if (i == path_end) continue;
        if (!allowed(static_cast<unsigned char>(uri[i]), i > path_end)) return false;
    }
    return uri.find("..") == std::string::npos;
}

std::string device_flag(const std::string& override_value, const std::string& device_query) {
    std::string uri = "amdgpu://";
    if (!override_value.empty()) {
        const bool ordinal = std::all_of(override_value.begin(), override_value.end(),
                                          [](unsigned char c) { return std::isdigit(c); });
        uri = ordinal ? "amdgpu://" + override_value : override_value;
        if (!device_uri_allowed(uri)) {
            throw std::invalid_argument("Loom --device must be an ordinal or a scheme://path URI");
        }
    }
    if (uri.find('?') == std::string::npos && !device_query.empty()) uri += "?" + device_query;
    return "--device=" + uri;
}
```

Replace the body of `build_server_argv` with this order. Validate the original string before removing `--device`, so a reserved flag still fails when it shares the string with a device override.

```cpp
std::vector<std::string> custom;
if (!custom_args.empty()) {
    const std::string error =
        utils::validate_custom_args(custom_args, reserved_custom_arg_flags());
    if (!error.empty()) {
        throw std::invalid_argument("Invalid custom loom-serve arguments:\n" + error);
    }
    custom = utils::parse_custom_args(custom_args);
}
const std::string override_device = take_device_override(custom);

std::vector<std::string> argv = {
    "--model=" + model_dir + "/" + kCardFile,
    "--listen=127.0.0.1:" + std::to_string(port),
    device_flag(override_device, device_query),
};
if (!preset.empty()) argv.push_back("--preset=" + preset);
argv.insert(argv.end(), serve_args.begin(), serve_args.end());
argv.insert(argv.end(), custom.begin(), custom.end());
return argv;
```

In `src/cpp/include/lemon/backends/loom/loom.h`, change the `loom_args` description to:

```text
Custom arguments to pass to loom-serve. --device=N selects AMDGPU ordinal N and keeps the bundle query.
```

## Tests

Update `check_launch_contract()` in `test/cpp/test_loom_contract.cpp`.

Keep the three checks that cover no override: benign `--workers=4`, an omitted preset, and serve flags in order. Replace the check named "A custom device and memory size follow the defaults, so they win" with these checks:

| Name | Call | Result |
|---|---|---|
| An ordinal replaces the default device and keeps the bundle query | `build_server_argv("/run", 1, "", {}, "--device=1 --memory_bytes=16gib", "completion_spin_ns=123")` | `--model=/run/model.json`, `--listen=127.0.0.1:1`, `--device=amdgpu://1?completion_spin_ns=123`, `--memory_bytes=16gib` |
| A spaced ordinal is the same override | `build_server_argv("/run", 1, "", {}, "--device 0", "")` | `--device=amdgpu://0` and no second device flag |
| A device URI without a query keeps the bundle query | `build_server_argv("/run", 1, "", {}, "--device=rdna://1", "completion_spin_ns=123")` | `--device=rdna://1?completion_spin_ns=123` |
| A device URI with a query is copied as written | `build_server_argv("/run", 1, "", {}, "--device=amdgpu://2?queue_count=1", "completion_spin_ns=123")` | `--device=amdgpu://2?queue_count=1` |

Add the following strings to the existing rejection loop, or to an equivalent `throws_exception` loop: `--device=1 --device=2`, `--device=`, `--device`, `--device=../x`, `--device=AMDGPU://1`, `--device=2?queue_count=1`. Each must throw.

From the repository root, build with the command in `docs/dev/getting-started.md`:

```bash
cmake --build --preset default
```

On Linux that produces `build/lemond` and `build/lemonade`. Then run the contract test:

```bash
ctest --test-dir build -R LoomContractTest --output-on-failure
```

## Documentation

`loom_args` text in `docs/dev/backends-reference.md` and `docs/guide/cli.md` is inside `<!-- BEGIN GENERATED -->` regions. Leave those regions untouched. After `lemond` is rebuilt, regenerate them:

```bash
python docs/tools/gen_backend_boilerplate.py --lemond build/lemond
```

`python docs/tools/gen_backend_boilerplate.py --check` is the CI drift check.

## Operator Use

Each catalog model stores its own Backend args. For three resident R9700 loads, set the model options as follows and set `max_loaded_models` to at least 3. This change does not alter slot accounting.

| Model | Backend args | Card on an all-R9700 machine |
|---|---|---|
| Hermes | `--device=2` | `amdgpu://2`, the same card as `rdna://2` |
| Honcho | `--device=1` | `amdgpu://1`, the same card as `rdna://1` |
| Embed | empty | `amdgpu://`, ordinal 0 |

The lab shim that rewrites `loom-serve` from `/run/lemonade-loom-device` is outside this repository. This change does not install, remove, or read that file.

## Files

| File | Action |
|---|---|
| `src/cpp/server/backends/loom/loom_bundle.cpp` | Add the three helpers and make `build_server_argv` emit one device flag |
| `src/cpp/include/lemon/backends/loom/loom.h` | Update the `loom_args` description |
| `test/cpp/test_loom_contract.cpp` | Replace the two-flag expectation and add the rejection cases |
| `docs/dev/backends-reference.md`, `docs/guide/cli.md` | Regenerated only, through `gen_backend_boilerplate.py` |
