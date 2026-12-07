andrewrothstein.docker_engine
=========
![Build Status](https://github.com/andrewrothstein/ansible-docker_engine/actions/workflows/build.yml/badge.svg)

Installs the Docker Container Engine from OS packages.

On Debian and Ubuntu the packages come from Docker's apt repository
(`/etc/apt/sources.list.d/docker-ce.list`), verified with the Docker release
key shipped in this role at `files/docker.asc` and installed to
`/etc/apt/keyrings/docker.asc`. Fedora and EL use Docker's rpm repositories;
Alpine, Arch Linux and Kali use the distribution's own packages.

Requirements
------------

See [meta/main.yml](meta/main.yml)

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------

```yml
- hosts: servers
  roles:
    - role: andrewrothstein.docker_engine
```

License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>
