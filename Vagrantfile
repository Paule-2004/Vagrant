# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure(2) do |config|
  # The most common configuration options are documented and commented below.
  # For a complete reference, please see the online documentation at
  # https://docs.vagrantup.com.

  # Every Vagrant development environment requires a box. You can search for
  # boxes at https://atlas.hashicorp.com/search.
  # an alternative to this Ubuntu 14.04 box is the "v0rtex/xenial64" with the 16.04 LTS
  config.vm.box = "ubuntu/jammy64" 

  config.vm.provider "virtualbox" do |vb|
    vb.memory = 512
    vb.cpus = 1
    vb.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]
    vb.customize ["modifyvm", :id, "--natdnsproxy1", "on"]
  end

  # access a port on your host machine (via localhost) and have all data forwarded to a port on the guest machine.

  config.vm.define "pauleS" do |server|
    server.vm.hostname = "pauleS"
    server.vm.network "private_network", ip: "192.168.56.110"

  server.vm.provision "shell", inline: <<-SHELL
      echo "=== Installation de apache2 ==="
      sudo apt-get update -y
      sudo apt-get install -y apache2
      #curl -sfL https://get.k3s.io | sh -
    SHELL
  end


  config.vm.define "pauleSW" do |serverworker|
    serverworker.vm.hostname = "pauleSW"
    serverworker.vm.network "private_network", ip: "192.168.56.111"

  serverworker.vm.provision "shell", inline: <<-SHELL
      echo "=== Installation de apache2 ==="
      sudo apt-get update -y
      sudo apt-get install -y apache2
      #curl -sfL https://get.k3s.io | sh -
    SHELL
  end

  #config.vm.network "forwarded_port", guest: 80, host: 8080

  # Create a private network, which allows host-only access to the machine
  # using a specific IP.
  #config.vm.network "private_network", ip: "192.168.188.110"
  #define a larger than default (40GB) disksize
  #config.disksize.size = '50GB'

  # set up Docker in the new VM:
  #config.vm.provision "shell", inline: "sudo apt-get update && sudo apt-get install -y nginx"
  #config.vm.provision :docker
  # install docker-compose into the VM and run the docker-compose.yml file - if it exists -  whenever the  VM starts (https://github.com/leighmcculloch/vagrant-docker-compose)
  #config.vm.provision :docker_compose, yml: "/vagrant/docker-compose.yml", run:"always"

end
