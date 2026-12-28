# Substrate/Polkadot node deployment ansible role

The role can deploy a Substrate node.

The relay chain node's `role` setting can be `validator`, `boot`, `full` (default) or `rpc`, and the parachain
node's `collator`, `rpc` or `full` (default). The role picks the default memory limits of the service: the parachain node's when
the mode runs one, the relay chain node's otherwise (see `_node_profiles` in `vars/main.yml`).
 
The role can work in `check mode` regardless of the current state of the infrastructure.
Use `--diff --check` CLI parameters to test changes before applying. 

## Role preferences


You can find all available variables and comments in the `defaults/main.yml` file.
Almost all default values of variables do not need to be changed.
You can redefine common or some very specific variables in your playbooks
or inventory files if you need.

You can find all available variables in the `vars/main.yml` file.

### What the host runs: `node_mode`

`node_mode` is required. It is a dict with one key, the mode, which holds the settings of the nodes that mode runs.
The binary installed from the polkadot-sdk release follows from the mode:

| Mode | Runs | Holds | Binary |
|---|---|---|---|
| `relay_chain` | a relay chain node | its relay chain settings | `polkadot` |
| `parachain_embedded_relay_chain` | a parachain node, with the relay chain node it embeds | `relay_chain` (settings), `parachain` (settings) | `polkadot-parachain` |
| `parachain_remote_relay_chain` | a parachain node that uses remote relay chain node(s) | `relay_chain_rpc_urls` (list, required), `parachain` (settings) | `polkadot-parachain` |

```yaml
node_mode:
  parachain_embedded_relay_chain:
    relay_chain:
      chain: westend
      pruning: 1000
    parachain:
      role: collator
      chain: asset-hub-westend
```

The settings (`chain`, `pruning`, `custom_options`, ...) and their defaults are documented in
`_node_relay_chain_defaults` and `_node_parachain_defaults` in `vars/main.yml`. Only the ones that differ from the
defaults need to be set.

#### Layers

Ansible replaces a dict variable instead of merging it, so the role merges the layers itself: it deep-merges
`node_mode` with every `node_mode__<suffix>` variable, in name order. A group can set `node_mode`, and a host
`node_mode__1_host` with only the settings it changes:

```yaml
# group_vars/kusama.yml
node_mode:
  relay_chain:
    chain: kusama
    pruning: 256

# host_vars/kusama-validator-1.yml
node_mode__1_host:
  relay_chain:
    p2p_private_key: "{{ vault_p2p_private_key }}"
```

Lists, such as `custom_options`, are replaced, not appended to: a layer that changes one repeats the whole list.

##### Naming the layers

The layers merge in **name** order, not in Ansible's variable precedence, and a later layer wins. With plain names,
`node_mode__host` would sort before `node_mode__playbook`, and the playbook-wide settings would override the host's.
So start each suffix with a number, its place in the merge, most general first:

| Level | Layer |
|---|---|
| inventory `group_vars/all.yml` | `node_mode` |
| inventory group, e.g. per chain | `node_mode__1_chain` |
| playbook `group_vars/all.yml` | `node_mode__2_playbook` |
| playbook group, e.g. per cloud | `node_mode__3_cloud` |
| host (`host_vars`, or a group per host) | `node_mode__4_host` |

* Use one digit, or pad the numbers to the same width: `10` sorts before `2`.
* Give each level its own name. The same name at two levels is one variable, and Ansible replaces it instead of
  merging: the host's `node_mode__4_host` would hide a group's `node_mode__4_host` entirely.
* The role doesn't check the names: a misordered layer merges in the wrong order without an error. To see the layers
  of a host in merge order, with the playbook's `group_vars` included:

  ```
  ansible <host> -i <inventory> --playbook-dir <playbook dir> -m debug \
    -a "msg={{ query('varnames', '^node_mode(__.+)?$') | sort }}"
  ```

#### Checks

Before anything changes on the host, the role checks the merged `node_mode` against the `merged_node_mode` schema in
`meta/argument_specs.yml`. It stops on:

* no mode, or more than one (also through layers);
* a section or setting the mode doesn't have, such as `relay_chain` settings in `parachain_remote_relay_chain`, or a
  misspelled setting;
* a value of the wrong type or not among the choices;
* a missing required value: `chain` or `chainspec`, `relay_chain_rpc_urls`, `chain_backup_url` for tar backups.

It also stops when a variable that `node_mode` replaced is set: the flat relay chain settings (`node_role`,
`node_chain`, `node_pruning`, ...), the flat parachain settings (`node_parachain_*`), and `node_binary_name`. The switches
`node_database_wipe` and `node_parachain_database_wipe` are not settings and stay flat variables.

## Requirements

* You have to be able to use `become`
* You have to set `node_mode`, with at least the `chain` or `chainspec` of each node it runs.

## Examples

### Wipe block storage before deploying

`ansible-playbook --tags "node" -e "node_database_wipe=true" -e "node_parachain_database_wipe=true" playbook.yml`

```yaml
- hosts: host1
  become: yes
  roles:
    - node
  vars:
    node_database_wipe: true
    node_parachain_database_wipe: true
```

### Restart nodes only

`ansible-playbook --tags "node" -e "node_binary_deployment=False"
-e "node_systemd_deployment=False" -e "node_force_restart=True" playbook.yml`

```yaml
- hosts: host1
  become: yes
  roles:
    - node
  vars:
    node_binary_deployment: false
    node_systemd_deployment: false
    node_force_restart: true
```

## Contributing

If you want to add functionality or change something, please, try to save backward compatibility.
A lot of playbook can be dependent on the role. Breaking changes should
be discussed in a common review.

## Chain IDs

The list doesn't contain all possible IDs and can be outdated.

Relaychain chain IDs:
```yaml
polkadot: "polkadot"
kusama: "ksmcc3"
westend: "westend2"
paseo:  "paseo"
rococo-local: "rococo_local_testnet"
```

Parachain chain IDs:
```yaml
statemine: "statemine"
statemint: "statemint"
westmint: "westmint"
```

## Example basic inventory

```
all:
  vars:
    node_app_name: company-chain
    polkadot_sdk_release: stable2612
    node_user: polkadot
    node_mode:
      relay_chain:
        chain: rococo-local
  children:
    validators:
      hosts:
        validator1:
          ansible_host: validator1.company.com
          node_mode__1_host:
            relay_chain:
              role: validator
              custom_options: ["--alice"]
        validator2:
          ansible_host: validator2.company.com
          node_mode__1_host:
            relay_chain:
              role: validator
              custom_options: ["--bob"]
    rpcs:
      hosts:
        rpc1:
          ansible_host: rpc1.company.com
          node_mode__1_host:
            relay_chain:
              role: rpc
    collators:
      vars:
        # Replaces the 'all' group's node_mode: a host runs one mode.
        node_mode:
          parachain_embedded_relay_chain:
            relay_chain:
              chain: rococo-local
            parachain:
              chain: shell
      hosts:
        collator1:
          ansible_host: collator1.company.com
          node_mode__1_host:
            parachain_embedded_relay_chain:
              parachain:
                role: collator
```
