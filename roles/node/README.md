# Substrate/Polkadot node deployment ansible role

The role can deploy a Substrate node.

A relay chain node runs as a validator when its `validator` setting is true, and a parachain node as a collator when
its `collator` setting is true. Otherwise they are full nodes.
 
The role can work in `check mode` regardless of the current state of the infrastructure.
Use `--diff --check` CLI parameters to test changes before applying. 

## Role preferences

The variables of the role, and their defaults, are in `defaults/main.yml`.

### What the host runs: `node_mode`

`node_mode` is required: a dict with one key, the mode, which holds the settings of its nodes.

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
      collator: true
      chain: asset-hub-westend
```

The settings and their defaults are in `_node_relay_chain_defaults` and `_node_parachain_defaults` in
`vars/main.yml`.

#### Layers

The role deep-merges `node_mode` with every `node_mode__<suffix>` variable, in name order. A group can set
`node_mode`, and a host `node_mode__1_host` with only the settings it changes:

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

Lists, such as `custom_options`, are replaced, not appended to.

##### Naming the layers

The layers merge in **name** order, not in Ansible's variable precedence, and a later layer wins: start each suffix
with a number, most general first.

| Level | Layer |
|---|---|
| inventory `group_vars/all.yml` | `node_mode` |
| inventory group, e.g. per chain | `node_mode__1_chain` |
| playbook `group_vars/all.yml` | `node_mode__2_playbook` |
| playbook group, e.g. per cloud | `node_mode__3_cloud` |
| host (`host_vars`, or a group per host) | `node_mode__4_host` |

* Use one digit, or pad the numbers to the same width: `10` sorts before `2`.
* Give each level its own name: the same name at two levels is one variable, which Ansible replaces.
* To see the layers of a host in merge order:

  ```
  ansible <host> -i <inventory> --playbook-dir <playbook dir> -m debug \
    -a "msg={{ query('varnames', '^node_mode(__.+)?$') | sort }}"
  ```

#### Checks

Before anything changes on the host, the role checks the merged `node_mode` against the `merged_node_mode` schema in
`meta/argument_specs.yml`: exactly one mode, no unknown or misspelled setting, the types, and the required values.

## Requirements

* You have to be able to use `become`
* You have to set `node_mode`, with at least the `chain` of each node it runs.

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
              validator: true
              custom_options: ["--alice"]
        validator2:
          ansible_host: validator2.company.com
          node_mode__1_host:
            relay_chain:
              validator: true
              custom_options: ["--bob"]
    rpcs:
      hosts:
        rpc1:
          ansible_host: rpc1.company.com
          node_mode__1_host:
            relay_chain:
              # Public RPC, served through nginx: more clients than the node's default 100.
              rpc_safe_endpoint:
                port: 9944
                max_connections: 1000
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
                collator: true
```
