The easiest way is to have a fresh installation of Ubuntu Linux 18.04 LTS (as it has Python 2.7). Although the instructions below represent fixed package versions, please use the latest available versions if possible (except Python).

## Update and install system packages

```shell
$ apt update && \
  apt upgrade -y && \
  apt install -y \
    build-essential \
    libbz2-dev \
    libffi-dev \
    liblzma-dev \
    libncurses5-dev \
    libncursesw5-dev \
    libreadline-dev \
    libsqlite3-dev \
    libssl-dev \
    llvm \
    python-dev \
    python-pip \
    python-virtualenv \
    wget \
    zlib1g-dev
```

## Install VirtualBox

* `curl -LO https://download.virtualbox.org/virtualbox/6.1.18/virtualbox-6.1_6.1.18-142142~Ubuntu~bionic_amd64.deb`
* `apt install -y ./virtualbox-6.1_6.1.18-142142~Ubuntu~bionic_amd64.deb`

## Install Vagrant

* `curl -LO https://releases.hashicorp.com/vagrant/2.2.16/vagrant_2.2.16_x86_64.deb`
* `apt install -y ./vagrant_2.2.16_x86_64.deb`
* `vagrant plugin install vagrant-vbguest --plugin-version 0.21`
* `reboot`

## Clone and setup the configuration repo

* `mkdir workspace && cd workspace`
* `git clone https://github.com/edx-olive/configuration.git && cd configuration`
* `git checkout gabor/fix-box-creation`
* `virtualenv vboxcreate && source vboxcreate/bin/activate`

* Comment out the mysqlclient install in the local requirements.txt. It is not needed on the builder machine and makes a lot of headache

* `pip install -r requirements.txt`

## Create a vagrant base box

It may happen that the box creation exists with a vboxfs issue, in that case run `vagrant vbguest && VAGRANT_USE_VBOXFS=true vagrant reload --provision`

Export the environment variables below.

```shell
export CONFIGURATION_VERSION="gabor/fix-box-creation"
export EDX_PLATFORM_VERSION="pooja/cherry-pick-pymongo-upgrade"
export ANALYTICS_API_VERSION="open-release/ginkgo.2"
export DISCOVERY_VERSION="opencraft-release/ginkgo.2-campus"
export ECOMMERCE_VERSION="open-release/ginkgo.2"
export INSIGHTS_VERSION="open-release/ginkgo.master"
export NOTIFIER_VERSION="open-release/ginkgo.2"
export CERTS_VERSION="open-release/ginkgo.2"
export DEMO_VERSION="open-release/ginkgo.master"
export FORUM_VERSION=" opencraft-release/ginkgo.2-campus"
export XQUEUE_VERSION="open-release/ginkgo.2"
```

* `cd vagrant/base/devstack/` 
* `vagrant up`

## Cleanup and package

* `vagrant ssh`
* `sudo su -`
* `apt clean -y`
* `dd if=/dev/zero of=/EMPTY bs=1M && rm -f /EMPTY`
* `cat /dev/null > ~/.bash_history && history -c && exit`
* `vagrant package --output package.box`

## Update base box on vagrantup

To upload a new version of the base box, you need to copy over the `package.box` created in the previous step and upload it to vagrantup (using the credentials from Vault). The commands from this point should be executed on your machine not the VM.

Now, you have to update the new version and get the SHA1 hash of the box by running `sha1sum package.box` and you can upload the box to https://app.vagrantup.com/edx-olive/boxes/ginkgo.2-campus-devstack