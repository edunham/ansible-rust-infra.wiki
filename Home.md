```
.
├── ansible.cfg
├── background.md
├── galaxy_roles.yaml
├── hosts.example
├── host_vars
│   ├── devmaster.example
│   └── prodmaster.example
├── LICENSE
├── pip_requirements.txt
├── provision
│   ├── bastion.yaml
│   ├── devmaster.yaml
│   ├── mac.yaml
│   ├── ndk.yaml
│   ├── playground.yaml
│   ├── prodmaster.yaml
│   └── proxy.yaml
├── README.md
├── roles
│   ├── bastion
│   │   ├── defaults
│   │   │   └── main.yaml
│   │   └── tasks
│   │       └── main.yaml
│   ├── buildmaster
│   │   ├── defaults
│   │   │   └── main.yaml
│   │   ├── files
│   │   │   ├── invalidate.sh
│   │   │   └── update-rust-dist-index.sh
│   │   ├── tasks
│   │   │   └── main.yaml
│   │   └── templates
│   │       ├── aws_cf_invalidate.rb
│   │       ├── aws_id.j2
│   │       ├── homu.cfg.j2
│   │       ├── master.cfg.txt.j2
│   │       ├── passwords.py.j2
│   │       ├── rust-bot-cert.pem.j2
│   │       ├── rust-bot-privkey.pem.j2
│   │       ├── rust-bot-sign-passphrase.j2
│   │       ├── rust-bot-sign-pubkey.asc.j2
│   │       ├── s3cfg.j2
│   │       ├── s3_directory_listing.cfg.j2
│   │       └── slave-list.txt.j2
│   ├── buildslave
│   │   └── tasks
│   │       └── main.yaml
│   ├── gitstats
│   │   ├── defaults
│   │   │   └── main.yaml
│   │   ├── gitstat_settings.py
│   │   └── tasks
│   │       └── main.yaml
│   ├── mac
│   │   ├── defaults
│   │   │   └── main.yaml
│   │   ├── files
│   │   │   ├── pf.conf
│   │   │   └── rust-buildbot-slave-stunnel-final.conf
│   │   └── tasks
│   │       └── main.yaml
│   ├── playground
│   │   ├── files
│   │   │   ├── arch-chroot
│   │   │   └── pacstrap
│   │   └── tasks
│   │       ├── main.yaml
│   │       └── playpen.yaml
│   ├── proxy
│   │   ├── defaults
│   │   │   └── main.yaml
│   │   ├── files
│   │   │   ├── conf.d
│   │   │   │   ├── github-proxy
│   │   │   │   ├── rust-lang-org-ssl
│   │   │   │   └── s3-bucket-proxy
│   │   │   └── sites-enabled
│   │   │       ├── crater.rust-lang.org
│   │   │       ├── crates.io
│   │   │       ├── doc.rust-lang.org
│   │   │       ├── play.rust-lang.org
│   │   │       └── www.rust-lang.org
│   │   └── tasks
│   │       └── main.yaml
│   └── ubuntu
│       ├── defaults
│       │   └── main.yaml
│       ├── files
│       │   ├── auto-upgrades
│       │   └── unattended-upgrades
│       └── tasks
│           └── main.yaml
├── site.yaml
├── tests
│   └── inventory
└── Vagrantfile
```