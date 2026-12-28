---
description: Build-time macros that expand into values or generated code during bundling.
---

# Macros

The **Macros** section documents the built-in macros available in Luaubundler.

Macros are evaluated during the **bundling process** and replaced with their resulting values or generated Luau code in the final output. This allows scripts to access build metadata, generate code automatically, or embed external resources without adding runtime overhead.

Macros in Luaubundler are organized into two categories:

* **Constants** — Macros that expand to fixed values such as build information or module metadata.
* **Functions** — Macros that perform build-time operations like reading directories, loading JSON files, or importing modules.

Using macros allows you to automate repetitive tasks and integrate build-time information directly into your scripts while keeping the runtime code lightweight and efficient.

