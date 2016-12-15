1. **Install [Homebrew](http://brew.sh)** 

   * (brew) is a package manager for osx
   * To install run the command below in the terminal
```sh
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

2. ** Install [Git](https://git-scm.com/downloads)**

  * Run the below command in the terminal
```sh
brew install git
```

3. ** Install [NVM](https://github.com/creationix/nvm) **

  * Nvm stands for node version manager. It lets you easily run multiple versions of node
  * Install via brew by running the commands below in the terminal
```sh
brew update
brew install nvm
mkdir ~/.nvm
echo export NVM_DIR=~/.nvm >> ~/.bash_profile
echo source $(brew --prefix nvm)/nvm.sh >> ~/.bash_profile
source ~/.bash_profile
```
