# Erlang Development setup
1. Install Erlang (http://www.erlang.org/downloads) - download and install right build matching target OS and architecture
1. Add `erlang\erlX.Y\bin` to your system `PATH`
1. Verify Erlang installation and path configuration : in shell/cmd type erl (optionally werl.exe in windows) - should start an erlang CLI
1. Install `node.js` (https://nodejs.org/en/download/)
1. Verify that Node.js is added to path : `node --version`
1. `npm` : Verify (`npm --version`) and update ` npm install --global npm@latest` (optionally if required)
1. Install git : (Windows) https://desktop.github.com/ and https://git-for-windows.github.io/
1. [Windows] Install C++ build tools (for erlscrypt and erloci) : http://landinghub.visualstudio.com/visual-cpp-build-tools
1. [Windows] add `cl.exe` and `msbuild.exe` to `PATH` : verify from cmd
1. Setup a development path. Referred to as `$ROOT` in rest of this document
1. Download and install `rebar`
    1. `cd $ROOT`
    1. `git clone https://github.com/rebar/rebar`
    1. `cd $ROOT\rebar`
    1. `./bootstrap` (`./bootstrap.bat` for windows)
    1. Add `$ROOT\rebar` to your system `PATH`

# Build DDErl
1. `git clone https://github.com/K2InformaticsGmbH/dderl` in `$ROOT`
1. cd `$ROOT\dderl`
1. `rebar get-deps`
1. `rebar compile`
1. [Deps:erloci compile] follow development Environment setup instruction at https://github.com/K2InformaticsGmbH/erloci

# Build MSI
1. Install and add to `PATH` wix tools : http://wixtoolset.org/releases/
1. Verify `candle.exe` and `light.exe` are accessible in cmd/bash
1. In `$ROOT\dderl`
1. `git checkout release`
1. `.\deps\erlpkg\windows\build_msi.escript -v`

# Contribute
Use your git credentials to login to github and push or pull request. If you are missing permissions please contact the original author of the Project.