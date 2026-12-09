# lustre-ansible
This repository contains scripts and Ansible-powered IaC playbooks for configuring RackTop's Linux-based Lustre configurations. This is work in progress and is at this moment not complete. There are a number of gaps in this stack and over time we are going to be filling them.

## Capabilities
### Out of scope
Once this project is fully implemented we expect certain functions to remain out of scope. The following things are going to remain out of scope for the foreseable future:
- Configuration of the "primary" network interface. Without this interface we cannot connect to the system in the first place, thus it is assumed to be managed outside of Ansible
- Configuration of storage all enclosures, which should only ever happen once
- Creation of ZFS pools which should only ever happen once
- Any package updates, firmware updates, etc., because the systems are assumed to have no access to external repositories and do not have any internal private repositories

### What should be covered
- BMC (remote management)
- Licensing and registration of the systems
- Basic network configuration beyond the "primary" interface, such as the heartbeat, infiniband, etc.
- Common system settings such as DNS, NTP, SELinux
- High availability and associated resource groups
- LNET (Lustre networking), via `lustreadm lnet`: networks, Multi-Rail across interfaces and networks, and peers (see "LNET" below)
- Lustre storage configuration, via `lustreadm dataset` (lustred creates, mounts and fails over the targets)

## Repository organization
We chose to make things fairly modular and loosely coupled. There is a primary playbook called `global-playbook.yml` which is a meta playbook and does not itself has much code. It however imports tasks and handlers from other files. The aim is to progressively develop new functionality and place it into new or existing files in the `tasks` directory.

### _tasks_ directory
The `tasks` directory contains a number of YAML files which are meant to be fragments that the `global-playbook.yml` imports. These files are groups of tasks in proper order and as we add new functionality or harden existing functionality. These units of functionality should be largely independent from each other. Functionality that's relatively tightly coupled together belongs in the same file, ideally. All _tasks_ belong in the tasks directory and they are grouped by function. We have tasks for configuring various parts of HA, Lustre, etc. Please review existing tasks file before creating new ones to determine whether additions should be placed into one of the already existing files or a new file is justified.

### _handlers_ directory
The `handlers` directory like the tasks directory contains a number of YAML files which contain handlers used by tasks that the `global-playbook.yml` imports. Like the tasks the handlers are also imported by the global playbook. Handlers are in this way made available to the tasks that utilize them. Handlers are in general not very different from tasks, other than their behaviour. Handlers once notified will only run once on each machine no matter how many times they are notified.

### _templates_ directory
The `templates` directory contains configuration file templates which Ansible is responsible for rendering and placing on the remote systems.

### _library_ directory
The `library` directory contains custom modules. As long as tasks are imported into the global playbook they are going to have access to custom modules in this directory.

## Getting started
### Setting up environment
While it is possible to get started in many ways, we document one method which is fairly straight forward and makes development and triggering of the automation quite easy.

The repository includes a `requirements.txt` file which contains all prerequisites. Ansible requires a POSIX-y environment, thus we assume that it is executed from Linux, Darwin or some BSD system. Python 3 is a core dependency of Ansible, which is written in Python. This should all work with Python 3.11 and newer. It may work with older versions of Python 3, but this is untested. To quickly get situated run the following command after checking out this repository:

#### Virtual environment
It is not necessary to do this, but it makes using and developing with Ansible much easier and decouples the user from the host system. It eliminates need for super-user access, which is otherwise required to install Python packages system-wide.

Create a fresh virtual environment in this directory with the following command.
```bash
$ python3 -m venv venv
```
This will create a brand new local Python installation. Next, we need to activate this "virtual" environment and install Ansible. For anything other than bash, please consult `virtualenv` documentation.
```bash
$ source venv/bin/activate
```
To deactivate the environment, simply run `deactivate` from the same shell where the environment was previously activated. To remove the environment entirely it is sufficient to delete the `venv` directory.

#### Ansible installation
Next, we need to install required packages. Please make sure the environment is active before performing this step. Exact versions of all packages are specified in the `requirements.txt` file, thus ensuring a fully reproducible build and execution environment.
```bash
$ pip install -r requirements.txt
```

#### Ansible configuration
To customize Ansible make changes to the `ansible.cfg` file in the repository. This file is relatively well documented. It will be used automatically unless another configuration file is explicitly specified.

#### Credentials
Ansible connects to remote systems over SSH and normally assumes key-based authentication. It is assumed that keys have already been setup on all remote systems for whichever user is going to be used to connect to them. It is also assumed that this user will have ability to execute tasks via `sudo`. Most tasks do require super-user privileges and will fail unless the given user can `sudo` and assume `root`'s role.

To bootstrap key-based authentication on freshly installed nodes, run the `bootstrap-keys.yml` playbook once. It generates a dedicated RSA 4096 key pair at `sensitive/ansible_id_rsa` on the control node (if not already present), logs in to every `lustre_nodes` host as `bsradmin` using the factory default password, installs the public key, and verifies key-based login. `ansible.cfg` points `private_key_file` at this key, so all subsequent runs use it. Password-based SSH requires `sshpass` on the control node. Use `-e bootstrap_user=<user>` to target a different remote account.
```bash
$ ansible-playbook -i inventory.yaml bootstrap-keys.yml
```

The SSH key only logs in as `bsradmin`; root access is still through `sudo`, which asks for `bsradmin`'s password. (The RHEL 8 STIG requires a password for `sudo` and forbids `root` logins over SSH, so neither a `NOPASSWD` rule nor a key for `root` is an option.) It is rather inconvenient to type in the password each time, so create a password file at the root of this checked out repository to avoid interactive prompting. _Please_ do not check this file into `git`. You may call it anything, but during development we called it `bsradminpass`, and `run.sh` and `run-bootstrap.sh` expect that name. The password must be in plain text, thus make sure this file is not wide open. Set very restrictive permissions to limit access.

##### Per-host passwords
The `bsradminpass` file is the `bsradmin` password of every node that has no password of its own. A node whose `bsradmin` password is different gets it as `ansible_become_password` in the inventory, encrypted with `ansible-vault` so that the inventory can be shared without exposing it. One vault password protects all of them:

```bash
$ umask 077; printf '%s\n' '<vault password>' > sensitive/vaultpass
$ ansible-vault encrypt_string --vault-password-file sensitive/vaultpass \
    --name ansible_become_password '<bsradmin password of the node>'
```

Paste the output under the node in the inventory:

```yaml
    ossnode2:
      ansible_host: 192.168.10.3
      ansible_become_password: !vault |
        $ANSIBLE_VAULT;1.1;AES256
        6634...
```

(It can equally go in `host_vars/<inventory name>.yml`.) The node's own password then takes the place of `bsradminpass` everywhere that node's password is needed:

- `sudo` on that node, including tasks other nodes delegate to it;
- the SSH login of `bootstrap-keys.yml`, which uses the factory default password only for nodes without one (`-e bootstrap_password=<password>` changes that default);
- the `confd` join to that node when it leads its pair's `confd` cluster (unless `confd_join_password` is set).

A witness listed under two inventory names needs the password under both.

`run.sh` and `run-bootstrap.sh` pass `sensitive/vaultpass` to Ansible as the vault password file when it exists (the `sensitive` directory is ignored by `git`), and otherwise prompt for the vault password when the inventory or `host_vars` hold encrypted values. Setting `ANSIBLE_VAULT_PASSWORD_FILE` overrides both. Running `ansible-playbook` directly, add `--vault-password-file sensitive/vaultpass` or `--ask-vault-pass`.

The control node's own `sudo` (used by `run.sh` for fapolicyd, below) also reads `bsradminpass`.

#### IPMI Credentials
This is only relavant to physical systems. If any hosts in the Inventory configuration have `configure_ipmi: true`, then it is necessary to create a credentials file in the repository containing the password for the IPMI interface. The username for the IPMI user is set via the `group_vars/all` file and should normally not change. Adjust the value of `ipmi_username` as necessary. The password is very sensitive and must be handled carefully. Create a directory at the root of this repository called `sensitive` and place into it a file called `creds.yaml`. The contents of this file look as follows where the placeholder must be replaced with the password for the `ipmi_username` user.
```yaml
---
ipmi_password: <password>
```

## Configuration
Once the environment is setup and you are ready to run the automation it is necessary to properly configure various settings specific to this environment. Two files govern these settings: `inventory.yaml` and `group_vars/lustre_nodes`. As this project matures we may find need for multiple groups and thus variable files for each such group. At this time only one group is actively used: `lustre_nodes`.

### Inventory file
We placed an example inventory file in the root of this repository. Ansible supports a number of styles (formats) for the inventory file. We chose YAML for its flexibility and inherently hierarchical nature. The inventory file is reasonably well commented to make it easier to get started. Please, copy `inventory.yaml.example` to `inventory.yaml` and fill it out according to the specifics in the environment.

### Organization of the inventory file
The top-most level in this file is a hash containing group names, each of which is itself a hash with a single key called `hosts`. Items in this hash are the hosts belonging to this group. Each group can also have variables assigned to it in the inventory file called _group variables_.

#### Hosts
The HA tasks look hosts up by fixed inventory names, so the Lustre servers must be named `ossnode1`, `ossnode2`, `mdsnode1` and `mdsnode2`. The real address of each host is supplied with `ansible_host`. The groups are:

- `oss` and `mds`: the two HA pairs. Each group sets `witness_instance` (see below), and may define a `zpools` list of the ZFS pools managed by that pair (see "ZFS pools and HA" below) and a `lustre_targets` list of the Lustre targets on those pools (see "Lustre targets" below).
- `cluster_witness`: the HA witness. One host can witness both pairs by listing it once per pair under different inventory names with the same `ansible_host`. Each entry sets `role` (`oss` or `mds`) and `witness_instance`, which must match the value on that pair's group.
- `lustre_nodes`: everything the playbooks configure (`oss`, `mds` and `cluster_witness`). The witness must be included so its facts are available when the HA peers are configured.

`witness_instance` selects the confd/hiavd service instance on the witness that serves a pair. The ha-witness RPM provides these instances:

| `witness_instance` | Witness services | hiavd config directory | hiavd port | confd ports |
|---|---|---|---|---|
| 0 | `confd`, `hiavd` | `/etc/racktop/hiavd/` | 4746 | 2379, 2380 |
| 1 | `confd@1`, `hiavd@1` | `/etc/racktop/hiavd_1/` | 4747 | 2381, 2382 |

The HA nodes always run the default services. Their hiavd uses the same port as their witness instance, so the nodes of a pair served by instance 1 also listen on 4747. When firewalld is running, the playbook opens these ports.

Every server in `oss` and `mds` must define `hostname`, `first_ha_node` (true on exactly one node of each pair), `ha_peer_ipaddr` (address of the peer), `admin_iface` (management interface, the only one confd uses for peer traffic), `hb_iface` (physical heartbeat link, excluded from confd client URLs; its NetworkManager connection is renamed to `hb0`), `hb_iface_ipaddr` (heartbeat address), `ipmi_ip_address`, `configure_ipmi`, `ib_addrs` and `license_file` (path to the system's `.oreg` license). Ansible will fail if only _some_ of the hosts define a variable that the playbooks reference. Interface addresses (`hb_iface_ipaddr` and the `ib_addrs` values) must be IPv4 CIDR, e.g. `192.255.0.1/24`; the playbooks fail otherwise. In the `ib_addrs` hash there are two keys, `ib0` and `ib1`. If only one interface is used, set the unused one to `null` so it is ignored.

#### Variables
To create variables applicable only to this group create another key at the same level of the hierarchy as `hosts` named `vars`. See example below where we create a variable called `widget_count`. Each group can have the same variables but with different values, which allows for a level of customization in playbooks based on the system's or group's role or purpose.
```yaml
oss:
  hosts:
    192.168.10.1:
    192.168.10.2:
  vars:
    widget_count: 5
```

### Group variables file
In addition to the inventory file which contains _all_ remote systems that Ansible needs to know about we created a `group_vars/example_lustre_nodes` variables file. This file should be named `lustre_nodes`, which will match the name of the group defined in the inventory file. Thus, variables in this file will be made available at runtime to all systems in the inventory which belong to the `lustre_nodes` group. This file is meant to provide environment-specific parameters, but unlike the inventory file where variables are specific to each system, these variables will apply to _all_ members of the `lustre_nodes` group. It sets `filesystem_name`, and `lustre_mgs_group` if the MGS is not on the `mds` pair.

### NTP
`tasks/ntp-setup.yml` points chrony on every node, the witness included, at the servers in `ntp_servers`, a list of hostnames or IP addresses. Set it in the inventory under `all: vars:` (see `inventory.yaml.example`), per group or host, in `group_vars/lustre_nodes`, or for one run with `-e ntp_servers=10.0.0.1,10.0.0.2`. Without it the public `pool.ntp.org` servers in `ntp_servers_default` are used, which needs internet access. Each server gets `ntp_server_options` (default `iburst`; for example `iburst maxpoll 16` where hardening requires it).

Only the time sources in `/etc/chrony.conf` are managed: its `server` and `pool` lines are replaced by a marked block of `server` lines, and every other setting in the file is kept. chrony checks the new file (`chronyd -p`) before it replaces the old one, chronyd is restarted only when the file changed, and it is enabled and started.

### confd cluster
Each HA pair has its own confd cluster of three members: the two nodes and the pair's witness instance. `tasks/confd-cluster.yml` makes the node with `first_ha_node: true` the leader, then joins the second node and then the witness instance to it with `confadm join`, and waits until the leader reports three members with none still a learner. confd's own auto-join is turned off (`DisableAutoJoin = true` in `confd.conf`) so that it cannot race these joins. The HA nodes run confd instance 0 (ports 2379 and 2380, opened in firewalld when it is running); a witness instance N listens on 2379 + 2N and 2380 + 2N. Members peer over each system's main IP address, and a joining member reaches the leader's bsrapid at `https://<leader main IP>:8443`.

Whether a member has joined is decided by the leader: it has joined only if the leader's cluster lists that member, so re-running the playbook does not rejoin anything. A witness instance that is still in some other cluster, typically the cluster of a pair that has since been reinstalled (same addresses, new cluster), is reset to a standalone confd and then joined to its pair's current cluster. That old cluster has lost its quorum, so the reset is done locally, the way confd itself leaves a cluster: the instance is stopped, its node data and `snapshots` directory are moved aside with a `.stale-<time>` suffix (instance N keeps them in `/var/racktop/confd_N`, instance 0 in its `DatabaseDir`, by default `/var/racktop/confd`), and it is started again. The second HA node is never reset automatically: if it is in another cluster the run stops, and it has to be removed from that cluster by hand (`confadm member remove`).

The join authenticates on the leader as `confd_join_username` (default `bsradmin`). Its password is `confd_join_password` from `sensitive/creds.yaml` when set there. Otherwise, joining as `bsradmin` to a leader that has its own password in the inventory (`ansible_become_password`, see [Per-host passwords](#per-host-passwords)), it is that password, and in every other case the contents of the `bsradminpass` file. It reaches `confadm` on standard input and from there its environment, never on a command line, and the join task's output is hidden.

### ZFS pools and HA
The playbooks never import a pool. Each pool in a pair's `zpools` must already exist and be visible, exported, to both nodes of the pair (`hwadm ls p` lists it on each). The HA tasks put each pool in a resource group of its own, named after it (`p_ost01` becomes `RG_ost01`, `oss01` becomes `RG_oss01`), on the node with `first_ha_node: true`. hiavd then imports the pool on that node and moves it between the two nodes from then on. Before that, the first node checks that both nodes see each pool, running `hwadm` on each node as an ordinary task (no node logs in to its peer), and stops with the pools each node is missing. Only the first node creates the resource groups, so the two nodes never race to create the same one, and the playbook waits until hiavd reports each pool healthy before going on. A pool already in a resource group is left where it is, so re-running the playbook never moves a pool that has failed over.

### LNET
`tasks/lnet-setup.yml` configures LNET on each Lustre server through `lustreadm lnet`, Multi-Rail throughout. The variables are documented in `group_vars/all`; set them per host or per group in the inventory. They are deliberately not defined in `group_vars/all`, which would take precedence over group variables in the inventory file.

- `lnet_networks` lists the server's networks in order, each with `nettype`, `netnum` and `ifaces`. The default (`lnet_networks_default`) is one `o2ib0` network over every interface in `ib_addrs`, which is Multi-Rail across those interfaces. To put each InfiniBand fabric on its own network, or to add Ethernet, list them:
  ```yaml
  lnet_networks:
    - {nettype: o2ib, netnum: 0, ifaces: [ib0]}
    - {nettype: o2ib, netnum: 1, ifaces: [ib1]}
    - {nettype: tcp, netnum: 0, ifaces: [ens1f0]}
  ```
  The first interface of the first network gives the server its primary NID. Networks are created in this order, and a network whose interfaces differ is rebound. Interfaces outside `ib_addrs` must already have an IPv4 address. Networks configured but not listed are reported, and removed if `lnet_prune_networks` is true.
- `lnet_manage_peers` (default true) configures every other Lustre server as a Multi-Rail peer with all of its NIDs, under its primary NID, or under its first NID on a network this server shares when it is not on the primary NID's network. Each server's NIDs are read from that server's lustred, so this also works with `--limit`. Peers are reconciled per network: a configured peer that is not a Lustre server or in `lnet_extra_peers` is removed. Peers found by discovery are left to LNET.
- `lnet_extra_peers` adds peers that are not servers in this inventory, such as clients or routers, each as `"primary-nid,other-nid,..."`.
- `lnet_discovery`, when set to true or false, turns LNET dynamic peer discovery on or off.
- `lnet_link_wait_timeout` (default 120) is how many seconds `lnet.service` waits at boot for the interfaces in `lnet_networks` to have a link before it imports `/etc/lnet.conf`. NetworkManager reports an IPoIB interface up before its InfiniBand port is active, and a network LNET creates then stays down, so the playbook installs a drop-in (`/etc/systemd/system/lnet.service.d/wait-link.conf`) that runs `/usr/local/sbin/lnet-wait-link` first. An interface still without a link after the timeout is logged and LNET starts anyway.

NIDs and network names are compared in LNET's canonical form, in which instance 0 has no number (`o2ib`, `10.0.0.1@o2ib`). This needs a lustreadm that keeps commas within a `--peer`, `--servicenode` or `--mgsnid` value, so that one value carries all the NIDs of one Multi-Rail node.

### Lustre targets
Lustre targets are managed by lustred through `lustreadm` (`tasks/lustre-storage.yml`); the playbook no longer runs `mkfs.lustre`, writes fstab entries or installs hiavd hook scripts. Each HA group lists its targets in the inventory:
```yaml
mds:
  vars:
    zpools:
      - p_mdt01
    lustre_targets:
      - pool: p_mdt01
        dataset: lustre-mdt00
        role: mgsmdt
```
- `role` is `mgt` (standalone MGS), `mgsmdt` (combined MGS and MDT), `mdt` or `ost`. Exactly one target serves the MGS, in the `lustre_mgs_group` pair (default `mds`).
- The MDT/OST index is the number that ends the dataset name (`lustre-ost03` is index 3) unless `index` is given, and must be unique among MDTs or among OSTs.
- Optional per target: `zfs_props` (added to lustred's defaults of `compression=lz4`, `mountpoint=none` and, for OSTs, `recordsize=1M`), `mount_options`, `mountpoint` (default `/lustre/<pool>/<dataset>`), `automount` (default `true`) and `options` (extra `mkfs.lustre` options lustred allows: `--param=`, `--network=`, `--comment=`).
- Service nodes are the target's HA pair and MGS NIDs are the nodes of the MGS pair. Each node is given with all of its LNET NIDs, primary first, read from lustred, so a Multi-Rail server is reachable on every network it is on.

A target is created on whichever node of its pair has the pool imported, then mounted, MGS first, then MDTs, then OSTs. lustred stores each target's settings as ZFS user properties, and hiavd asks lustred to mount and unmount a pool's targets when it imports and exports the pool, so targets follow their pool on failover. An existing target is never reformatted or changed: the playbook reports one whose role, index, service nodes or MGS NIDs differ from the inventory, since changing those needs the file system stopped (`lustreadm dataset modify --writeconf`).

This requires a platform build in which lustred manages targets and hiavd calls it on import and export; the playbook checks for `lustreadm pool` and stops otherwise. Re-running the playbook on a system set up by an earlier version removes the old hook scripts and the `/storage` Lustre fstab entries; targets already mounted under `/storage` stay mounted there until their next unmount, and lustred mounts them under `/lustre` from then on.

## Running the playbook
### Runtime dependencies
#### Licensing and registration
Each HA node needs its own BrickStor license, a system-specific `.oreg` file supplied by RackTop. Set the host's `license_file` inventory variable to that file, either absolute or relative to the root of this repository (for example `inputs/registration/ossnode1.oreg`). Registration is the first thing the playbook does: on hosts that are not yet registered it copies the file over and applies it with `licadm register --file <file> --eula-signer <license_eula_signer>`, then restarts the platform services.

To obtain the offline registration key RackTop needs to generate a system's `.oreg` file, run `sudo /usr/racktop/sbin/licadm register` on that system without `--file`.

As previously mentioned, the `global-playbook.yml` is the primary playbook which aggregates tasks and handlers from several files. This is the playbook which must be executed.
The following command assumes that the user executing tasks on the remote systems is called `bsradmin`, the password lives in the `bsradminpass` and inventory is in the `inventory.yaml` file.
```bash
$ ansible-playbook -u bsradmin --become-password-file bsradminpass -v -i inventory.yaml global-playbook.yml
```

Registration runs by default. To skip it, for example while the `.oreg` files are not yet available, add `-e perform_registration=false`.

`run.sh` wraps that command: `bash run.sh <inventory-file>`, run from the root of this repository with the `bsradminpass` file in place. `run-bootstrap.sh` does the same for `bootstrap-keys.yml`.

`run.sh` takes an optional second argument naming another playbook, for example `bash run.sh <inventory-file> etc-hosts-playbook.yml` to manage only `/etc/hosts`. `etc-hosts-playbook.yml` runs the same `tasks/etc-hosts.yml` as `global-playbook.yml` (where it can also be run alone with `--tags etc_hosts`). The managed block in `/etc/hosts` holds `etc_hosts_global` from `group_vars/all`, `etc_hosts_entries` from the inventory (for example under `all: vars:`), and one line per Lustre node mapping its `hostname` to `ansible_host`, or to `etc_hosts_address` when set. Entries outside the block are left alone.

### fapolicyd on the control node
On a hardened (STIG) control node, fapolicyd denies every process, root included, from opening a Python file that is not in its trust database. Ansible has to read this repository's own plugins in `library/`, `filter_plugins/` and `test_plugins/`, so without trust entries the run fails at the first custom module with `[Errno 1] Operation not permitted`, after warnings that the filter and test plugins were skipped.

`run.sh` takes care of this. When fapolicyd is active it rebuilds `/etc/fapolicyd/trust.d/lustre-ansible` from the plugins' current contents with `fapolicyd-cli` (through `sudo`, using the `bsradminpass` file), reloads the trust database and waits until every plugin can be opened before it starts Ansible. Trust is pinned to each file's SHA-256, so edited, added and removed plugins are picked up on the next run. When running `ansible-playbook` directly instead, refresh the trust by hand first:

```bash
$ sudo fapolicyd-cli --file add "$PWD/library/" --trust-file lustre-ansible
$ sudo fapolicyd-cli --file add "$PWD/filter_plugins/" --trust-file lustre-ansible
$ sudo fapolicyd-cli --file add "$PWD/test_plugins/" --trust-file lustre-ansible
$ sudo fapolicyd-cli --update
```

After editing plugins, `sudo fapolicyd-cli --file update --trust-file lustre-ansible && sudo fapolicyd-cli --update` refreshes the entries.

`ansible.cfg` turns on pipelining for every connection type for the same reason: without it Ansible writes each module to an `AnsiballZ_*.py` file in `~/.ansible/tmp` and fapolicyd denies opening it.

### Key manager
`tasks/keymgr-config.yml`, run by the global playbook right after registration, points keymgrd on the Lustre servers (the `oss` and `mds` pairs) at a KMIP key manager. It installs each server's `certauth.pem`, `clientkey.pem` (mode 0600) and `clientcert.pem` from `inputs/keymgr/<inventory name>/` to `/etc/racktop/keymgrd/`, and sets `Type`, `KmipHost` and `KmipZone` in `/etc/racktop/keymgrd/keymgrd.conf` from `kmip_type` (default `Fornetix`, the keymgrd type for a KMIP key manager), `kmip_host` and `kmip_zone` under `all: vars:` in the inventory, leaving every other setting in that file as it is. While neither `kmip_host` nor `kmip_zone` is set the step is skipped, and setting only one stops the run. A server that does not have all three certificate files in `inputs/keymgr/<inventory name>/` is skipped and left unchanged, with a note saying which files are missing. keymgrd is restarted only when a file or setting changed. The certificate folders are ignored by git, since they hold private keys.

## Development
The repository is organized in a modular fashion to ease development. We should aim for tasks files which are relatively standalone and complete a single objective. It may make sense to have files which combine objectives when those objectives are related and the file isn't so long that developing and debugging it is becoming a burden. It may make sense to have variables in the global playbook, but you are more likely to benefit from variables defined in individual task blocks. There are examples of this in the repo. It makes sense to do this when the variable is only used in one place, or perhaps in a handful of tasks, in which case it has to be defined in each task, since the scope of the variable does not extend beyond the scope of the given task.

Because we may not always want to run _all_ the tasks imported by the global playbook we can create a minimized version of the global playbook by copying the global playbook and commenting out all but the included files that we need to run. This will speed-up development and debugging efforts.




Notes:
MDS / MGS pool configuration

Pool names for metadata/management servers:
p_mdt01

Clarify with Max whether we should have two pools, both with `mdt` in their names, where one of those two pools will contain the management dataset as well as the metadata dataset and the second pool will contain _only_ the metadata dataset.

Clarify also whether there will be more than one Lustre dataset per pool.
p_mdt02

p_mgt01

Dataset names for metadata/management servers:
p_mdt01/lustre-mdt
p_mgt01/lustre-mgt01

Pool names for object storage servers:
p_ost01
p_ost02

Dataset names for object storage servers:
p_ost01/lustre-ost01
p_ost02/lustre-ost01
