Cubic runs on distributions based on Ubuntu 18.04.5 Bionic and above.

### Ubuntu and Derivatives

Install Cubic using the following commands:

    sudo apt-add-repository universe
    sudo apt-add-repository ppa:cubic-wizard/release
    sudo apt update
    sudo apt install --no-install-recommends cubic

Note: The `--no-install-recommends` option should be used to prevent the packages that Cubic depends on from installing additional unnecessary software.

On some systems you may first need to manually add the repository key for Cubic:

    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys B7579F80E494ED3406A59DF9081525E2B4F1283B

### Debian

 1. Make sure you have `dpkg` version 1.21 or higher.

    Debian `bookworm` already includes `dpkg` version 1.21.20, so you can skip this step if you are running Debian `bookworm` or newer.

    However, if you are running Debian `bullseye`, you will need to install `dpkg` version 1.21.20 and its required (newer) dependencies as well.

    I temporarily used the `bookworm` repositories to do make sure I got all of the necessary packages.

    _However, be careful with this hack, as this may break your system._

        cd /etc/apt
        cp sources.list sources.list.original
        sed -i "s|bullseye|bookworm|g" sources.list
        apt update

        apt install dpkg

        cp sources.list.original sources.list
        apt update

 2. Install Cubic.

        apt-add-repository ppa:cubic-wizard/release
        apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 081525E2B4F1283B
        apt update
        apt install cubic
