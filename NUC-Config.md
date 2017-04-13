# Objective
Describe the setup in terms of delta from default ubuntu 16.04.2 install

## Networking
* Chromium Browser

from desktop

* Samba

Allow drives to be accessible from Win PC

`sudo apt install samba`

Edit /etc/samba/smb.conf - follow details from [this](http://askubuntu.com/questions/820549/ubuntu-16-samba-server-with-windows-10-client-tutorial-howto) page 

## Development
curl, node, npm, yarn, docker, git

### docker
`sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D`

`sudo apt-add-repository 'deb https://apt.dockerproject.org/repo ubuntu-xenial main'`

`sudo apt-get update`

`apt-cache policy docker-engine`

`sudo apt-get install -y docker-engine`
`sudo usermod -aG docker $(whoami)`

### sublime text 3

`    sudo add-apt-repository -y ppa:webupd8team/sublime-text-3 \
    sudo apt-get update \
    sudo apt-get install sublime-text-installer`


Then install via software centre see [link](http://tipsonubuntu.com/2015/03/27/install-sublime-text-2-3-ubuntu-15-04/)

