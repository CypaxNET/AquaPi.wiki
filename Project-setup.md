# Install Git
1. In the console enter `sudo apt-get install git`

# Clone repository
1. `cd ~`
1. `git clone https://github.com/CypaxNET/AquaPi.git`
1. `cd ~/AquaPi`
1. `git checkout origin/develop`
1. `git submodule update --init --recursive`

To update the repository any time later type  
`git pull --recurse-submodules origin develop`

# Install qt packages
1. `sudo apt-get install qt5-default qt5-qmake libegl1-mesa libgles2-mesa`

# Install wiringPi
(from https://projects.drogon.net/wiringPi/)
1. `cd ~/AquaPi/git_submodules/wiringPi`
1. `./build`

Test if it works:  
`gpio -v` -  should say something like "_This Raspberry Pi supports user-level GPIO access._"  
`gpio readall` - should display a table of all GPIOs

# Install Apache2
1. `sudo apt-get install apache2`
1. `sudo apt-get install php`
1. `sudo a2enmod cgid`
1. `sudo service apache2 restart`



