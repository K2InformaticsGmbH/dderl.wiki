### Building with WIX
1. Create environment variable `WINSDKBIN` pointing to latest version of Microsoft Windows SDK bin path (for example `C:\Program Files (x86)\Microsoft SDKs\Windows\v7.0A\Bin\x64`) ensure `Uuidgen.Exe` exists in the path
1. Append `%WINSDKBIN%` to `%PATH%` environment variable
1. [Install Wix](http://wix.codeplex.com/downloads/get/762937)
1. Create Environment variable `%WIXBIN%` pointing to  WIX installation binary path (e.g. `C:\Program Files (x86)\WiX Toolset v3.8\bin`)
1. Append `%WIXBIN%` to `%PATH%` environment variable
1. Execute `rebar3 as prod release`
1. Execute `rebar3 as prod erlpkg`
1. Installer MSI will be generated in `_build/prod/rel/erlpkg`