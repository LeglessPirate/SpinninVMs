Vagrant.configure("2") do |config|
    config.vm.box = "ubuntu/jammy64"  # Ubuntu 22.04 base
  
    config.vm.hostname = "devops-control"  # identifying name
  
    config.vm.provider "virtualbox" do |vb| #provisioning the VM
      vb.memory = "16384"  # ram amount
      vb.cpus = 4 #cpu cores
      vb.name = "DevOps Control VM"
    end
  
    config.vm.network "public_network"  # Bridged for internet access
  
    # Sync your project folder into the VM
    config.vm.synced_folder ".", "/vagrant"
  
    # Provision with Ansible
    config.vm.provision "ansible" do |ansible|
      ansible.playbook = "playbook.yaml"
      ansible.become = true
    end
  end