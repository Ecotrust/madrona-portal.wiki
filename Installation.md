# Installation on Ubuntu 22.04+

## Requirements
* git
* python

## For Local Development (from Windows, Mac, or Linux):
It is recommended that you do any development in a VM -- this will also solve for developing on an operating system that is NOT Ubuntu.
The maintainers of this repo prefer to use Vagrant to bootstrap creating the VM. You will find a Vagrantfile in this repo.
* Install Vagrant
* Modify the Vagrant file to fit your needs
   * Depending on your host OS, look to keep your edits inside of the relevant Windows, Mac, or Linux section.
* Pay close attention to the `config.vm.synced_folder`, and be sure they match the next section on `Cloning the code`!

Once you code is cloned (below) and you Vagrantfile is configured, run `vagrant up` to turn your VM on, then `vagrant ssh` to connect to your VM's command line.

### Setting up your new VM
```
sudo apt update
sudo apt upgrade
cd /usr/local/apps
sudo chown vagrant ./
```

### WARNING
At the time of this writing, the Vagrantfile creates `/usr/local/apps/madrona_portal/` on your VM guest, instead of "madrona-portal" (as is on your VM host). Please adjust your Vagrantfile or your commands (after 'Cloning the code') and remember this difference when debugging any issues. There may also be references to the companion apps being installed to `/usr/local/apps/madrona-apps` rather than the `apps` directory in your `madrona-portal` module. It is recommended you adjust your Vagrantfile as necessary.

## Cloning the code

For the purposes of this installation guide, we will be placing this `madrona-portal` module in 
* `/usr/local/apps/`
And we will be cloning all of the required dependency modules in
* `/usr/local/apps/madrona-portal/apps`

```
mkdir /usr/local/apps/
cd /usr/local/apps
git clone https://github.com/Ecotrust/madrona-portal.git
cd madrona-portal/apps/
git clone https://github.com/Ecotrust/django_url_shortener.git
git clone https://github.com/Ecotrust/madrona-analysistools.git
git clone https://github.com/Ecotrust/madrona-features.git
git clone https://github.com/Ecotrust/madrona-manipulators.git
git clone https://github.com/Ecotrust/madrona-scenarios.git
git clone https://github.com/Ecotrust/marco-map_groups.git
git clone https://github.com/Ecotrust/mp-accounts.git
git clone https://github.com/Ecotrust/mp-data-manager.git
git clone https://github.com/Ecotrust/mp-drawing.git
git clone https://github.com/Ecotrust/mp-explore.git
git clone https://github.com/Ecotrust/mp-layers.git
git clone https://github.com/Ecotrust/mp-proxy.git
git clone https://github.com/Ecotrust/mp-visualize.git
git clone https://github.com/Ecotrust/p97-nursery.git
```
Then, depending on if you want to install a pre-configured instance, grab the appropriate module:
* `mida-portal`: Mid-Atlantic Regional Council on the Ocean (MARCO) Ocean Data Portal
* `wcoa`: West Coast Ocean Alliance (WCOA) Ocean Data Portal
* `wc-offshore-portal`: OROWindMap
```
git clone https://github.com/Ecotrust/mida-portal.git
git clone https://github.com/Ecotrust/wcoa.git
git clone https://github.com/Ecotrust/wco-offshore-portal.git
```
## Install Dependencies
```
sudo apt install git postgresql postgresql-contrib postgis libjpeg-dev redis-server python3-venv -y
```
### Ubuntu 22.04 (Jammy)
```
sudo apt install postgresql-server-dev-14
```
### Ubuntu 24.04 (Noble)
```
sudo apt install postgresql-server-dev-16
```
### More dependencies (these may be required and were in past installation documentation)
```
sudo apt install python3 python3-dev python3-virtualenv python3-pip gdal-bin python3-gdal libgdal-dev
```
