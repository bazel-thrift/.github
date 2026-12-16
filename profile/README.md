# Bazel Thrift

Modular, Bzlmod-native Bazel rules and tooling for **Apache Thrift** and **FBThrift** (Bazel 8+).

## Architecture

`rules_thrift` separates IDL graph modeling from language packaging:

* **Language-agnostic core (`@rules_thrift//thrift`):** `thrift_library` and `ThriftInfo` model `.thrift` sources, transitive include roots, and `strip_include_prefix`, paired with a replaceable compiler toolchain (`@rules_thrift//thrift:toolchain_type`).
* **TreeArtifact codegen:** Language rules never predict generated filenames. Services, structs, and namespaces compile once per `thrift_library` via aspects, with include-path validation actions catching ambiguous includes and header collisions.
* **Replaceable toolchains & provider-agnostic integration:** Each language layer brings its own toolchain type without forcing unrelated language rulesets into downstream dependency graphs.

## Repositories

| Repository | Scope |
| :--- | :--- |
| [rules_thrift](https://github.com/bazel-thrift/rules_thrift) | Core `thrift_library` rules, C++ (`fbthrift` / Apache Thrift), provider-agnostic Python, and Gazelle extension (`gazelle/`). Additional languages (Java, Go, Rust, etc.) coming soon. |

## Contributing

We welcome maintainers and contributors across C++, Python, Java, Go, Rust, and Gazelle. Open an issue or pull request in [rules_thrift](https://github.com/bazel-thrift/rules_thrift) to get involved.
