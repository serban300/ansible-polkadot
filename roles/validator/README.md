validator
=========
This role runs the Polkadot validator of a metanode, as in the
[metanode setup guide](https://github.com/paritytech/metanode-docs/blob/main/operators/setup.md)
("1. Run a validator" and "CPU and memory"). It deploys it with the [node](../node/README.md) role and these settings:

- the `polkadot` binary and its two PVF worker binaries, from the polkadot-sdk release in `polkadot_sdk_release`;
- the systemd service `polkadot-validator`, with its data in `/var/lib/polkadot-validator`;
- warp sync (`--sync=warp`);
- two RPC servers on localhost: `9944` with safe methods, for your collators and monitoring, and `9945` with unsafe
  methods, for key rotation. Never expose or proxy `9945`;
- WebRTC for light clients on the P2P port (`30333`, TCP and UDP), advertised on the public IP the node role detects;
- Prometheus metrics on localhost only;
- priority over collators on the same machine: `CPUWeight=1000`, `MemoryLow=32G`, `OOMScoreAdjust=-900`,
  `ManagedOOMPreference=avoid`, and no memory cap.

Every other variable and `node_mode` setting of the node role keeps its default, or the value you set. The validator's
settings above come as the last `node_mode` layer (`node_mode__9_validator`), so they win over yours.

Requirements
------------
- The validator's network key, as the `p2p_private_key` relay chain setting of `node_mode`. Validators refuse to start
  without a fixed one. Generate it once with `polkadot key generate-node-key` and keep it secret, for example with
  Ansible Vault.
- Open TCP and UDP `30333` in the firewall, and forward both behind NAT.
- The machine must meet the [hardware requirements](https://github.com/paritytech/metanode-docs/blob/main/operators/hardware.md).
  The validator needs seccomp, which is only available on x86-64.

Example
-------
```yaml
- hosts: validators
  become: true
  roles:
    - paritytech.chain.validator
  vars:
    node_mode:
      relay_chain:
        p2p_private_key: "{{ vault_node_p2p_private_key }}"
```

After the first start, follow "After the first start" in the guide: bond and validate, then generate session keys
with `author_rotateKeysWithOwner` on `http://localhost:9945`.
