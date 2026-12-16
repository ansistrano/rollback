Ansistrano Rollback
===================

[![CI](https://github.com/ansistrano/rollback/actions/workflows/ci.yml/badge.svg)](https://github.com/ansistrano/rollback/actions/workflows/ci.yml)

**Atomic releases and instant rollbacks for PHP, Python, Ruby and Node.js applications, straight from Ansible.**

**ansistrano.rollback** rolls back an application deployed with [ansistrano.deploy](https://github.com/ansistrano/deploy). It doesn't redeploy anything: the previous release is still on the servers, so the role points the `current` symlink back to it and, by default, deletes the release you rolled back from.

Quick Start
-----------

```
$ ansible-galaxy install ansistrano.deploy ansistrano.rollback
```

Use the same `ansistrano_deploy_to` (and `ansistrano_version_dir` and `ansistrano_current_dir`, if you changed them) as in your deployment playbook:

```yaml
---
- name: Roll back my app
  hosts: all
  vars:
    ansistrano_deploy_to: "/var/www/my-app"
  roles:
    - { role: ansistrano.rollback }
```

```
$ ansible-playbook -i hosts rollback.yml
$ ansible-playbook -i hosts rollback.yml -e ansistrano_rollback_to_release=20260310091544Z
```

Documentation
-------------

* [ansistrano.com](https://ansistrano.com/docs/rolling-back): the complete, searchable Ansistrano documentation
* [Rolling back](https://github.com/ansistrano/deploy/blob/master/docs/rollback.md): how it works, role variables, hooks and the variables available in them

Sponsors
--------

Ansistrano is free and open source thanks to its [sponsors](https://ansistrano.com/docs/sponsors). If it saves your company time or money, please consider [sponsoring Ansistrano on GitHub](https://github.com/sponsors/ansistrano).

Testing
-------

The role is tested in GitHub Actions on `ubuntu-latest` with a modern `ansible-core` setup. For local development, use the Docker runner:

```bash
./scripts/test-in-docker.sh syntax
./scripts/test-in-docker.sh integration
```
