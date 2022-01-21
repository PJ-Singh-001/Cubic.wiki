Cubic runs on distributions based on Ubuntu 18.04.5 Bionic and above.

Install Cubic using the following commands:

    sudo apt-add-repository universe
    sudo apt-add-repository ppa:cubic-wizard/release
    sudo apt update
    sudo apt install --no-install-recommends cubic

Note: The `--no-install-recommends` option should be used to prevent the packages that Cubic depends on from installing additional unnecessary software.

On some systems you may first need to manually add the repository key for Cubic:

    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys B7579F80E494ED3406A59DF9081525E2B4F1283B