---
description: >-
  Compile-time constants provided by Luaubundler that expose build information
  and environment flags.
---

# Constants

Constants are built-in values provided by **Luaubundler** that are replaced at bundle time. These constants allow you to access useful build information or environment flags directly in your code without needing to define them manually.

Because constants are resolved during the bundling process, they introduce no runtime overhead and can be used to conditionally enable features, debugging logic, or environment-specific behavior.

Examples of constants include:

* `LBN_DEBUG` – indicates whether the bundle is built in debug mode
* `LBN_VERSION` – the current project or build version
* `LBN_BUILD_DATE` – the timestamp or date of the build

Each constant is expanded during compilation, making it easy to write code that adapts to different build environments while keeping the final bundle clean and optimized.

See the individual pages below to learn more about each available constant.
