
Vagrant.configure("2") do |config|

  config.vm.box = "ubuntu/jammy64"

  # Ansible Controller
  config.vm.define "controller" do |vm|
    vm.vm.hostname = "controller"
    vm.vm.network "private_network", ip: "192.168.100.10"

    vm.vm.provider "virtualbox" do |vb|
      vb.name = "Ansible-Controller"
      vb.memory = 2048
      vb.cpus = 2
    end
  end

  # Managed Nodes
  {
    "DB" => "192.168.100.11",
    "Web1" => "192.168.100.12",
    "Web2" => "192.168.100.13"
  }.each do |hostname, ip|

    config.vm.define hostname do |vm|
      vm.vm.hostname = hostname
      vm.vm.network "private_network", ip: ip

      vm.vm.provider "virtualbox" do |vb|
        vb.name = "Ansible-#{hostname}"
        vb.memory = 1024
        vb.cpus = 1
      end
    end

  end

end
