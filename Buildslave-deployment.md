# Ansible management.

Buildslave deploying is 90% of what you'll want to use this repository for.  Buildslave deployment uses the [`ansible-julia_buildslave`](https://github.com/staticfloat/ansible-julia_buildslave) repository to setup the environment for all of the buildslaves used by [build.julialang.org](https://build.julialang.org).

## Repository organization

Ansible playbook files are saved as `.yml` files, and contain a list of "plays", e.g. sets of commands that are applied to a set of hosts.  For instance, in the `buildslaves.yml` file, one of the first things that is done is to connect to all "ancient" buildslaves (e.g. CentOS 5 and lower) and execute the raw shell command `yum -y install python-simplejson`.  This is necessary for ansible function and is used to bootstrap the system up to a point that ansible can actually connect to the system and control it.

The Ansible playbook files can bring in libraries of functionality known as "roles".  These are commonly broken down by service, e.g. one could have an `nginx` role, or a `buildslave` role, but more exotic roles exist such as a [`repo-epel`](https://github.com/staticfloat/ansible-role-repo-epel) role to install the necessary files to access the [EPEL](https://fedoraproject.org/wiki/EPEL) repositories on CentOS.  When a playbook demands a particular Ansible role, check [staticfloat's repo list](https://github.com/staticfloat?tab=repositories) for anything containing "role" in its name first, as chances are he's forked it and modified it in some way to get it to work with the buildslaves.  When installing roles locally, always clone them with the name specified in the whatever ansible playbook you're attempting to run, e.g. `ansible-role-repo-epel` should be cloned into a directory called `repo-epel`.

The [`hosts` file](https://github.com/staticfloat/julia-ansible-scripts/blob/master/hosts) contains a (hopefully up-to-date) list of all hosts managed by this repository, along with usernames and SSH ports.  This is all considered non-sensitive information and so is unencrypted.

The various `.ps1` files are powershell scripts to be run on a windows host directly or over RDP. These setup a Windows machine with things such as SSH and Cygwin such that they are ready to become buildslaves.

Installation playbooks such as [`gcc_install.yml`](https://github.com/staticfloat/julia-ansible-scripts/blob/master/gcc_install.yml), [`cmake_install.yml`](https://github.com/staticfloat/julia-ansible-scripts/blob/master/cmake_install.yml), [`tar_instal.yml`])(https://github.com/staticfloat/julia-ansible-scripts/blob/master/tar_install.yml) are recipes to build newer versions of tools that are needed on buildslaves (especially ancient ones) that don't have a prepackaged version readily available.  These tools install to `~/local`, and as such require a bit of environment variable modification (Adding paths to `PATH` and `LD_LIBRARY_PATH`, performed [this line](https://github.com/staticfloat/julia-ansible-scripts/blob/8fc82221954b7196db7b84f36687cc0ecf428e3b/buildslaves.yml#L54) in `buildslaves.yml` at the time of this writing).

The `files/` directory contains static files that get copied onto targets.

The `secret/` directory contains files that should be encrypted via [`git-crypt`](https://github.com/AGWA/git-crypt), things like passwords, etc...  If you need access to the contents of these encrypted files, ask @staticfloat about a GPG key.

The `templates/` directory contains files that get copied onto targets but need some variables spliced into them.

## Ansible-based deployment

The buildslave configuration is deployed and managed by [Ansible](https://www.ansible.com), which will need some configuration before this repository can be used.  In particular, you will need to download some ansible roles, first and foremost the [`ansible-julia_buildslave`](https://github.com/staticfloat/ansible-julia_buildslave) role for deploying buildslaves.  Clone that repository into a directory named `julia_buildslave` within a `roles` directory, such as `~/src/ansible-roles/julia_buildslave`.  Next, edit `~/.ansible.cfg` so that it resembles the following:

```
[defaults]
roles_path=~/src/ansible-roles
```

This allows ansible to find the roles we need it to, and cloning further roles (with the appropriate names) will allow us to use more roles within our playbooks.  Once we've got the roles [`julia_buildslave`](https://github.com/staticfloat/ansible-julia_buildslave), [`repo-epel'](https://github.com/staticfloat/ansible-role-repo-epel) and [`startup_script`](https://github.com/staticfloat/ansible-role-startup_script) cloned, we are now ready to run the `buildslaves.yml` script.  As an example, we will run it on only a subset of the buildslaves by using the "limit" or `-l` switch:

```
$ ansible-playbook -i hosts -v buildslaves.yml -l buildslave_osx10.11-x64,buildslave_win6.1-x64
```

If all goes well, this command should always end with the buildslave fully functional and happy as a clam.  More realistically, some error has reared its ugly head, but the verbose output should allow you to crush it with extreme prejudice.  If all else fails, examine the `.yml` files in the appropriate `tasks/` directory of whichever ansible role failed (for example, [here are the tasks](https://github.com/staticfloat/ansible-julia_buildslave/tree/master/tasks) in the `julia_buildslave` repository) and figure out why that step is failing.

## Manual deployment

Some hosts don't want to be managed by Ansible.  Some hosts need a manual touch because they are shared by other users and you don't want to upgrade packages willy-nilly all over the place.  To do so, simply mimic the instructions encoded in the [tasks directory](https://github.com/staticfloat/ansible-julia_buildslave/tree/master/tasks) of the `julia_buildslave` role.  In particular, the [`install_buildbot.yml`](https://github.com/staticfloat/ansible-julia_buildslave/blob/master/tasks/install_buildbot.yml) file is the most critical, and can be easily replicated by hand.

Specifically, a minimal buildslave configuration can be created with:
```
sudo yum install curl git gcc gcc-c++ gcc-gfortran m4 kernel-devel python python-devel rpmdevtools openssl-devel libedit-devel
mkdir ~/buildbot
cd ~/buildbot
virtualenv sandbox
source sandbox/bin/activate
pip install buildbot-worker
sandbox/bin/buildbot-worker create-worker --keepalive=100 --umask 0o22 worker build.julialang.org:9989 <buildworker_hostname> <buildworker_password>
echo 'Elliot Saba <staticfloat@gmail.com>' > worker/info/admin
echo 'Julia <buildworker_hostname>' > worker/info/host
```

It is also useful to install the buildslave aliases [as done by `misc.yml`](https://github.com/staticfloat/ansible-julia_buildslave/blob/2757b7ee996715df4e11f73dbfaebe557daab19a/tasks/misc.yml#L50-L56), doable with the following commands:
```
curl -L https://raw.githubusercontent.com/staticfloat/ansible-julia_buildslave/master/files/buildslavealiases -o ~/buildslavealiases
echo "source ~/buildslavealiases" >> ~/.bashrc
```
This allows you to type the commands `buildslave_start` and `buildslave_stop` to easily administer the buildslave process on your machine.

## Build master reconfiguration

When adding a new buildslave, the buildmaster must be configured to accept it as well.  Modify the [`inventory.py`](https://github.com/staticfloat/julia-buildbot/blob/master/master/inventory.py) file to include whatever the new buildslave is, and add the slave to whatever builders it needs to be added to.

An example of this is shown for [the addition of the `centos7.2-ppc64le` buildslave](https://github.com/staticfloat/julia-buildbot/commit/54289240e4dcd728f326a1c40a249128cb796c49), which added a new buildslave and a new architecture (`ppc64le`) to the inventory of buildslaves, and added a the new buildslave to the `tarball` builder.