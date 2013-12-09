Note this requires that you have installed [ansible](http://ansibleworks.com/) via `pip install -U ansible` first.

```
# -*- mode: ruby -*-
# vi: set ft=ruby :
  
# Vagrantfile API/syntax version. Don't touch unless you know what you're doing!
VAGRANTFILE_API_VERSION = "2"

Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
  config.vm.box = "precise64"
  config.vm.box_url = "http://files.vagrantup.com/precise64_vmware_fusion.box"
  config.vm.network  :public_network, ip: "10.0.0.199"
  
  config.vm.provider :vmware_fusion do |v|
    v.vmx["memsize"] = "512"
  end
    
  config.vm.provision "ansible" do |ansible|
      ansible.playbook = "playbook.yml"
  end
end
```