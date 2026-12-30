Vagrant.configure("2") do |config|
  config.vm.box = "oraclelinux/9"
  config.vm.box_url = "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/9.json"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = 2048
    vb.cpus = 2
  end

  config.vm.define "server" do |server|
    server.vm.hostname = "vagrant-server"
    server.vm.network "private_network", ip: "192.168.56.10"
  end

  config.vm.define "client1" do |client1|
    client1.vm.hostname = "vagrant-client1"
    client1.vm.network "private_network", ip: "192.168.56.11"
  end

  config.vm.define "client2" do |client2|
    client2.vm.hostname = "vagrant-client2"
    client2.vm.network "private_network", ip: "192.168.56.12"
  end
end
