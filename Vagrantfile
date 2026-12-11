#--- Vagrantfile starts below 

Vagrant.configure("2") do |config|
    config.vm.box = "debian/bookworm64"

    config.vm.provider "virtualbox" do |vb| 
        vb.memory = "512"
    end

    config.vm.provision "shell", inline: <<-SHELL
        apt-get update
        timedatectl set-timezone Europe/Madrid
        timedatectl set-ntp true
    SHELL

    config.vm.define "srv-dhcp" do |dhcp|
        dhcp.vm.hostname = "srv-dhcp"
       dhcp.vm.network "private_network", ip: "192.168.56.10"
    end

    config.vm.define "srv-dns" do |dns|
        dns.vm.hostname = "srv-dns"
        dns.vm.network "private_network", ip: "192.168.56.11"
    end

    config.vm.define "srv-web" do |web|
        web.vm.hostname = "srv-web" 
        web.vm.network "private_network", ip: "192.168.56.12"
    end

    config.vm.define "cliente1" do |client|
        client.vm.hostname = "cliente1"
        client.vm.network "private_network", type: "dhcp", auto_config: false
    end

    config.vm.define "impresora" do |printer|
        printer.vm.hostname = "impresora"
        printer.vm.network "private_network", type: "dhcp", auto_config: false
    end
end
#-- End Vagrantfile