# -*- mode: ruby -*-
# Vagrantfile — 4 VM для тестирования DNS с Ansible
#
# vagrant up && ansible-playbook -i inventory/hosts.yml site.yml

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.box_check_update = false

  config.vm.provider "virtualbox" do |vb|
    vb.memory = "512"
    vb.cpus = 1
    vb.linked_clone = true
  end

  servers = [
    { name: "ns1",    ip: "192.168.1.10", role: "primary" },
    { name: "ns2",    ip: "192.168.1.11", role: "secondary" },
    { name: "cache",  ip: "192.168.1.12", role: "caching" },
    { name: "fwd",    ip: "192.168.1.13", role: "forwarding" },
  ]

  servers.each do |srv|
    config.vm.define srv[:name] do |node|
      node.vm.hostname = srv[:name]
      node.vm.network "private_network", ip: srv[:ip]
      node.vm.provider "virtualbox" do |vb|
        vb.name = "dns-#{srv[:role]}"
      end
    end
  end
end
