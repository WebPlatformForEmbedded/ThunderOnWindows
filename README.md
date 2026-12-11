# ThunderOnWindows
Instructions on how to build Thunder on Windows can be found in the bottom section of the Thunder README:
* [Windows Build](https://github.com/rdkcentral/Thunder#windows-build)

The Visual Studio build uses the default [Version.h](include/bridge/meta/Version.h)
and [WarningReportingConfig.h](include/bridge/meta/WarningReportingConfig.h)
headers from `include/bridge/meta`. `Directory.Build.props` adds `include/bridge`
to the include path, so they resolve as `meta/Version.h` and `meta/WarningReportingConfig.h`.
CMake builds generate both headers in the `meta` folder of the core build tree instead.
