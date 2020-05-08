https://app.vagrantup.com/generic/boxes/gentoo

```shellsession
$ vagrant init generic/gentoo
$ vagrant up
```

```
Vagrant.configure("2") do |config|
  config.vm.box = "generic/gentoo"
end
```

```shellsession
$ vagrant box list
```