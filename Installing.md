Add installation tips for your platform here:

## On Mac OS X

### Using Homebrew

- Install homebrew: http://brew.sh/
- Install prerequisites: ```brew install cmake homebrew/science/opencv portaudio cryptopp node```
- Install module: ```npm install seifnode```

## On Ubuntu 14.04.3 LTS / Cloud 9 (http://c9.io)

### Using Linuxbrew

- Install linuxbrew: http://linuxbrew.sh/

```ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install)"```

```sudo apt-get install build-essential```

```echo 'export PATH="/home/ubuntu/.linuxbrew/bin:$PATH"' >>~/.bash_profile```

```echo 'export MANPATH="/home/ubuntu/.linuxbrew/share/man:$MANPATH"' >>~/.bash_profile```

```echo 'export INFOPATH="/home/ubuntu/.linuxbrew/share/info:$INFOPATH"' >>~/.bash_profile```

- Install Python

```sudo apt-get install python3.5-dev```

- Install prerequisites: ```brew install cmake python homebrew/science/opencv portaudio cryptopp node```

> This step fails to install opencv. I haven't figured out what is wrong yet...

- Install module: ```npm install seifnode```

