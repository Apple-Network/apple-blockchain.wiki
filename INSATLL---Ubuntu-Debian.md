We have an experimental GUI installer (x86_64) for Ubuntu 18.04 Desktop and newer and Debian Buster w GUI and newer. There is also an experimental GUI installer for ARM64 Ubuntu and Debian/Raspberry Pi OS 64. Binary CLI tools can be found in /usr/lib/apple-blockchain/resources/app.asar.unpacked/daemon/

Follow below install instructions for Ubuntu 20.04 LTS. If you are installing on Ubuntu 18.04 LTS you should use Python 3.7 instead: sudo apt-get install python3.7-venv python3.7-distutils python3.7-dev git lsb-release -y

sudo apt-get update
sudo apt-get upgrade -y

# Install Git
sudo apt install git -y

# Checkout the source and install
git clone https://github.com/Apple-Network/apple-blockchain.git --recurse-submodules
cd apple-blockchain

sh install.sh

. ./activate


## **To Update/Upgrade from previous version**

cd apple-blockchain
. ./activate
apple stop -d all
deactivate
git fetch
git checkout latest
git reset --hard FETCH_HEAD --recurse-submodules

# If you get RELEASE.dev0 then delete the package-lock.json in apple-blockchain-gui and install.sh again

git status

# git status should say "nothing to commit, working tree clean", 
# if you have uncommitted changes, RELEASE.dev0 will be reported.

sh install.sh

. ./activate

apple init



This is normally done by executing apple stop -d all from the upgrade example above.
But it doesn't hurt to double check using ps -Af | grep apple to make sure there are no apple processes left running. You may have to manually kill the apple daemon if an install and apple start was performed without first running apple stop -d all

If all else fails, rebooting the machine and restarting the apple daemon/processes usually does the trick.