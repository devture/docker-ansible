# Ansible Docker container image

The goal of this project is to provide an up-to-date version of [Ansible](https://www.ansible.com/) and [agru](https://github.com/etkecc/agru) that people can run in a ([Docker](https://www.docker.com/)) container.

This project was created for [spantaleev/matrix-docker-ansible-deploy](https://github.com/spantaleev/matrix-docker-ansible-deploy) (see [Using Ansible via Docker](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/ansible.md#using-ansible-via-docker)).


## Building

If you need to build it yourself, instead of using the [ghcr.io/devture/ansible](https://github.com/devture/docker-ansible/pkgs/container/ansible) image that we publish to the GitHub Container Registry.

```bash
docker build -t ghcr.io/devture/ansible:latest -f Dockerfile .
```

## Releases

The image is built for `linux/amd64` and `linux/arm64`.

Releases are tagged automatically as `<ansible version>-<release>` (e.g. `14.0.0-r0-0`), where `<ansible version>` is the exact version of Alpine's `ansible` package in the image.

A push to `main` always refreshes the `latest` tag. It also creates a new release if the `Dockerfile` or image platforms changed since the previous release of the same Ansible version. A weekly scheduled run releases new `ansible` packages that Alpine starts offering, and does nothing otherwise.

Prefer a tagged release over `latest`, so that tools like [Renovate](https://docs.renovatebot.com/) can keep it up to date for you.

## Usage


### Usage against a remote SSH host

If you can connect to the remote server using SSH, use the following command:

```bash
cd /some/ansible-project

docker run \
-it \
--rm \
-w /work \
--mount type=bind,src=`pwd`,dst=/work \
--mount type=bind,src=$HOME/.ssh/id_ed25519,dst=/root/.ssh/id_ed25519,ro \
--entrypoint=/bin/sh \
ghcr.io/devture/ansible:latest
```

You can execute `ansible-playbook` commands as per normal now.


### Usage against the same host

If you'd like to run Ansible in a container on the server, and then target that same server from inside the container, use this:

```bash
cd /some/ansible-project

docker run \
-it \
--rm \
--privileged \
--pid=host \
-w /work \
--mount type=bind,src=`pwd`,dst=/work \
--entrypoint=/bin/sh \
ghcr.io/devture/ansible:latest
```

When invoking the `ansible-playbook` commands, ensure that:

- you *either* add `--connection=community.docker.nsenter` to the command (e.g. `ansible-playbook --connection=community.docker.nsenter ...`)

- *or* that you've set `ansible_connection=community.docker.nsenter` for each host that needs it in your Ansible `hosts` file


## Password hashing

Ansible's `password_hash` filter uses Alpine's native password hashing for MD5-crypt, SHA-256-crypt, SHA-512-crypt and bcrypt (`blowfish`). Ansible deprecated its Passlib backend in core 2.21 and has given no removal date for the fallback. See the [Ansible core 2.21 porting guide](https://docs.ansible.com/projects/ansible-core/2.21/porting_guides/porting_guide_core_2.21.html#engine).

The image no longer includes Passlib. If your scripts import `passlib` directly, install `py3-passlib` in a derived image. Migrate playbooks that rely on the fallback to a native scheme. Adding the package to a derived image also restores Passlib-only schemes for as long as Ansible retains the fallback.


## SSH host keys and passphrases

Since Ansible 2.21, forked workers lose the controlling terminal, so SSH cannot prompt you (neither to confirm an unknown host key, nor for the passphrase of an SSH key).

This image therefore sets `StrictHostKeyChecking accept-new`: keys of previously unknown hosts are accepted automatically and a *changed* host key still fails loudly. To verify host keys yourself, mount your own `known_hosts` file (`--mount type=bind,src=$HOME/.ssh/known_hosts,dst=/root/.ssh/known_hosts,ro`).

For a passphrase-protected SSH key, use an [ssh-agent](https://man.openbsd.org/ssh-agent) instead of mounting the key: `--mount type=bind,src=$SSH_AUTH_SOCK,dst=/ssh-agent --env SSH_AUTH_SOCK=/ssh-agent`.
