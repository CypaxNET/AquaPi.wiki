# Install Git
1. In the console enter `sudo apt-get install git`

# Clone repository
1. `cd ~`
1. `git clone https://github.com/CypaxNET/AquaPi.git`
1. `git checkout origin/develop`
1. `cd git_submodules/common_docu/`
1. `git checkout origin/develop`
1. `cd ../..`
1. `cd git_submodules/wiringPi/`
1. `git checkout origin/master`
1. `cd ../..`
1. `git pull --recurse-submodules`

# Install qt packages
1. `sudo apt-get install qt5-default qt5-qmake libegl1-mesa libgles2-mesa`

# Install wiringPi
(from https://projects.drogon.net/wiringPi/)
1. `cd ~/AquaPi/git_submodules/wiringPi`
1. `./build`

Test if it works:  
`gpio -v` -  should say something like "_This Raspberry Pi supports user-level GPIO access._"  
`gpio readall` - should display a table of all GPIOs
