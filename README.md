# ThunderOnWindows
Instructions on how to build Thunder on Windows can be found in the bottom section of the Thunder README:
* [Windows Build](https://github.com/rdkcentral/Thunder#windows-build)

The Visual Studio build uses the default [Version.h](include/bridge/meta/core/Version.h)
and [WarningReportingConfig.h](include/bridge/meta/core/WarningReportingConfig.h)
headers from `include/bridge/meta/core`. `Directory.Build.props` adds `include/bridge/meta`
to the include path, so they resolve as `core/Version.h` and `core/WarningReportingConfig.h`.
CMake builds generate both headers in the `meta/core` folder of the build tree instead.
