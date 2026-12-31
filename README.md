andrewrothstein.docker_engine
=========
![Build Status](https://github.com/andrewrothstein/ansible-docker_engine/actions/workflows/build.yml/badge.svg)

Installs the Docker Container Engine from OS packages.

On Debian and Ubuntu the packages come from Docker's apt repository
(`/etc/apt/sources.list.d/docker-ce.list`), verified with the Docker release
key shipped in this role at `files/docker.asc` and installed to
`/etc/apt/keyrings/docker.asc`. Fedora and EL use Docker's rpm repositories;
Alpine, Arch Linux and Kali use the distribution's own packages.

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.docker_engine
  src: https://github.com/andrewrothstein/ansible-docker_engine.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-docker_engine/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.docker_engine
```

Either way, the roles this one depends on are installed from git at the commits pinned in [meta/requirements.yml](meta/requirements.yml).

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
