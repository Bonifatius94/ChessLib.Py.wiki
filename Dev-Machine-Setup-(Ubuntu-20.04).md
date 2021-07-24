## Update Apt Packages

You might want to refresh the apt packages after launching Ubuntu for the first time.
I know this sounds ridiculous when you just got yourself a fresh OS copy and installed it, but well ...

```sh
sudo apt-get update && sudo apt-get upgrade -y
```

## Quickstart Using Docker

For a quickstart, set up your dev machine as a VM (e.g. Ubuntu 20.04 hosted by VirtualBox).
After successfully creating the VM, use following commands to install all essential dev tools (git, docker, good text editor).

```sh
# install docker (e.g. Ubuntu 20.04)
sudo apt-get update && sudo apt-get install -y git docker.io
sudo usermod -aG docker $USER && reboot

# download the project's source code (if you haven't done before)
git clone https://github.com/Bonifatius94/ChessLib.Py
cd ChessLib.Py

# install the 'Visual Studio Code' text editor (optional)
sudo snap install code --classic
```

For creating builds you can use the Dockerfile-dev script wrapping up the entire build / test
toolchain as a Docker image. Following command runs build + install + test CI/CD tasks automatically
for your dev convenience.

```sh
docker build . --file Dockerfile-dev -t "chesslib-dev"
```

This should be it. All crucial dev tools have been successfully set up. You're good to go.

## Full-Stack C / Python IDE Environment

For better dev experience, you might as well want to set up a more complex dev environment
that's capable of linting code files properly, doing the build jobs without Docker, etc.

To do so, you can pretty much copy all commands from the Dockerfile-Dev script and run them
as both environments are based on Ubuntu 20.04. See following summary:

```sh
# install GCC build tools and required python packages
sudo apt-get update && sudo apt-get install -y build-essential python3 python3-dev python3-pip
pip3 install numpy asserts setuptools
```

For creating non-dockerized builds you can run following commands:

```sh
# run package rebuild (as non-root user) and execute the unit tests
python3 setup.py install --user
python3 tests/test.py
```