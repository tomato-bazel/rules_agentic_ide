<!-- Generated from //docs:README.md.tmpl. Edit that file, then: bazel run //docs:module_readme.write -->
# rules_agentic_ide

Project a normalized RDF knowledge graph into per-IDE **agent configs** — skills,
rulesets, and MCP servers for Claude Code, Copilot, and Cursor — with Bazel +
Apache Jena (`rules_jena`).

## Use it

Add the registry to `.bazelrc`. Bazel asks registries in order, so keep it first:

```
common --registry=https://registry.tbzl.dev/
common --registry=https://bcr.bazel.build/
```

Then in `MODULE.bazel`:

```starlark
bazel_dep(name = "rules_agentic_ide", version = "0.0.4")

# MODULE.bazel — resolves from the fastverk registry (registry.fastverk.com)
```

See the package `BUILD.bazel` / `defs.bzl` for the available rules. Part of the
tomato-bazel distribution.
