![Travis (.org)](https://img.shields.io/travis/K2InformaticsGmbH/dderl.svg)
![Coveralls github](https://img.shields.io/coveralls/github/K2InformaticsGmbH/dderl.svg)
![GitHub](https://img.shields.io/github/license/K2InformaticsGmbH/dderl.svg)
![GitHub release](https://img.shields.io/github/release/K2InformaticsGmbH/dderl.svg)
![GitHub Release Date](https://img.shields.io/github/release-date/K2InformaticsGmbH/dderl.svg)
![GitHub commits since latest release](https://img.shields.io/github/commits-since/K2InformaticsGmbH/dderl/3.3.1.svg)

# Erlang Development setup
1. Install Erlang (http://www.erlang.org/downloads) - download and install right build matching target OS and architecture
1. Add `erlang\erlX.Y\bin` to your system `PATH`
1. Verify Erlang installation and path configuration : in shell/cmd type erl (optionally werl.exe in windows) - should start an erlang CLI
1. Install `node.js` (https://nodejs.org/en/download/)
1. Verify that Node.js is added to path : `node --version`
1. `npm` : Verify (`npm --version`) and update ` npm install --global npm@latest` (optionally if required)
1. Install git : (Windows) https://git-scm.com/downloads
1. Follow setup instructions at https://github.com/k2informaticsgmbh/erlscrypt to set up environment for erlscrypt.
1. Setup a development path. Referred to as `$ROOT` in rest of this document
1. Download and set up 
    1. `cd $ROOT`
    1. `mkdir rebar3`
    1. `cd rebar3`
    1. Download rebar3 from https://s3.amazonaws.com/rebar3/rebar3
    1. Add `$ROOT\rebar3` to your system `PATH`

# Build DDErl
1. `git clone https://github.com/K2InformaticsGmbH/dderl` in `$ROOT`
1. cd `$ROOT\dderl`
1. `NO_OCI=true rebar3 get-deps`
1. `NO_OCI=true rebar3 compile`
1. To compile with erloci follow setup instruction at https://github.com/K2InformaticsGmbH/erloci and execute the above two commands without `NO_OCI=true`

# Build MSI
1. Install and add to `PATH` wix tools : http://wixtoolset.org/releases/
1. Verify `candle.exe` and `light.exe` are accessible in cmd/bash
1. In `$ROOT\dderl`
1. `git checkout release`
1. `.\deps\erlpkg\windows\build_msi.escript -v`

# Contribute
Use your git credentials to login to github and push or pull request. If you are missing permissions please contact the original author of the Project.