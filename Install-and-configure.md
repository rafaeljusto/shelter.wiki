# Install

## debian package

This is the easy option for Linux users. We recommend to install the Debian package via terminal, so you can answer all the initial setup questions to start the service properly.

    sudo dpkg -i shelter_<version>_<arch>.deb

## docker

To run the repository Docker version, you can run the following command.

    sudo docker run -d -P rafaeljusto/shelter

To retrieve the ports from the container just type the command bellow.

    sudo docker ps