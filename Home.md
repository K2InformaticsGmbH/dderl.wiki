# Erlang Development setup
1. Install Erlang (http://www.erlang.org/downloads) - download and install right build matching target OS and architecture
1. Add `erlang\erlX.Y\bin` to your system `PATH`
1. Verify Erlang installation and path configuration : in shell/cmd type erl (optionally werl.exe in windows) - should start an erlang CLI
1. Install `node.js` (https://nodejs.org/en/download/)
1. Verify that Node.js is added to path : `node --version`
1. `npm` : Verify (`npm --version`) and update ` npm install --global npm@latest` (optionally if required)
1. Install git : 
1. Setup a development path. Referred to as `$ROOT` in rest of this document
1. Download and install `rebar`
    1. `cd $ROOT`
    1. `git clone https://github.com/K2InformaticsGmbH/rebar`
    1. `cd $ROOT\rebar`
    1. `./bootstrap` (`./bootstrap.bat` for windows)
    1. Add `$ROOT\rebar` to your system `PATH`

# Build DDErl
1. `git clone https://github.com/K2InformaticsGmbH/dderl` in `$ROOT`
1. cd ``
1. cd 
https://github.com/K2InformaticsGmbH/erloci
# Build MSI
