# How to build from source on HamoniKR 4.0

REF : https://docs.activitywatch.net/en/latest/installing-from-source.html

```
# clone
git clone --recursive https://github.com/ActivityWatch/activitywatch.git

# edit aw-server/Makefile as below:

build: aw_webui
	pip install appdirs
	poetry install

# install rustup
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
rustup install nightly
rustup default nightly

# nodejs 14
curl -sL https://deb.nodesource.com/setup_14.x | sudo bash -
cho "deb [signed-by=/usr/share/keyrings/yarnkey.gpg] https://dl.yarnpkg.com/debian stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt install -y nodejs

# others
sudo apt-get install libsqlite3-dev
sudo apt-get install python3-venv
sudo apt install python3-dev

# venv
python3 -m venv venv
source venv/bin/activate

# build
make build

# run the following to package it:
make package


```

### TBD
Some errors have detailed explanations: E0220, E0407, E0437, E0658.
For more information about an error, try `rustc --explain E0220`.
error: could not compile `rocket`

To learn more, run the command again with --verbose.
warning: build failed, waiting for other jobs to finish...
error: build failed
make[1]: *** [Makefile:19: aw-server] 오류 101