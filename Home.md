Welcome to the vccw_add_jenkins wiki!

This repository is the demo code of the WordBench Kyoto session.
This codes will install jenkins to vccw.


## (1) Download

## (2) Install
<pre>
vccw
├── provision
│   ├── cookbooks
│   └── site-cookbooks
│       ├── vccw
│       │   ├── attributes
│       │   ├── recipes
│       │   └── templates
│       │       └── default
│       ├── wp-jenkins           **********************[into this directory]
│       │   ├── attributes
│       │   ├── recipes
│       │   └── templates
│       │       └── default
│       └── wpcli
├── spec
│   └── default
└── www
</pre>

## (3) Edit Vagrantfile
<pre>
chef.add_recipe 'wpcli'
chef.add_recipe 'wpcli::install'
if true != _conf['disable_vccw_cookbook']
  chef.add_recipe 'vccw'
end
chef.add_recipe 'wp-jenkins'       #******************  Add
</pre>

## (4) Command
<pre>
vagrant provision
</pre>

