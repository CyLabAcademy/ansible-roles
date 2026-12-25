# os

## Description

Various OS-level settings suitable for hosts used as CyLab Security Academy platform components like challenge
servers or webshell toolbox servers.

Like all other roles in this collection, this currently targets contemporary Ubuntu releases only.

### Package upgrades

While disabled by default, this role includes a way to programmatically upgrade installed packages
([`upgrade_packages: "yes"`](#role-variables)). This may be useful in situations where CI workflows
are used to administrate servers.

### Automatic reboots

Ubuntu installs new kernels by itself but never reboots into them. Set
[`automatic_reboot_time`](#role-variables) to have a host check once a day, at that time, and reboot if
an installed update needs it.

Hosts that cover for each other need different times, far enough apart for the first to be back. Give
all but one of them an `automatic_reboot_delay_days` as well, so that a kernel that breaks a host takes
that one and leaves a day to stop the rest. Nothing checks that the first came back, which suits a few
hosts. A larger fleet needs something that reboots one host at a time and checks the others first.

- Turn it off on a host, for example to keep it up for forensics:
  `systemctl disable --now automatic-reboot.timer`.
- Put a pending reboot off by the host's delay: `touch /run/reboot-required`.

A host started from another's image does not inherit its reboots, provided it has its own machine-id
(`cloud-init clean --machine-id`).

### Limited maximum journald size

This role
[limits](https://www.freedesktop.org/software/systemd/man/journald.conf.html#SystemMaxUse=) the
maximum size of the `journald` journal to less than the 4GB default cap, in order to prevent logged
events such as SSH connections or the launching of Docker containers from exhausting a small root
storage device at runtime.

### Custom ephemeral port range

The operating system's ephemeral port range (`/proc/sys/net/ipv4/ip_local_port_range`) can be
customized. This may be useful in order to make sure that the ephemeral port range does not conflict
with application-specific port assignments, such as [`cmgr_port_range`](../cmgr/README.md).

### Hostname

This role can optionally set a machine's hostname via the `hostname` role variable.

## Role Variables

| Name | Description | Default |
| --- | --- | --- |
| `upgrade_packages` | If set to `"yes"`, run `apt-get update && apt-get upgrade` when this role is run. If set to `"dist"`, runs `apt-get update && apt-get dist-upgrade` instead. Be careful when running this, as packages used by other roles may be affected. Note that (unless manually disabled), Ubuntu already automatically installs essential security updates via `unattended-upgrades`. | `"no"` |
| `journald_max_size` | Maximum size of retained journald logs. Applies to both volatile and persistent log storage. | `500M` |
| `ephemeral_port_range` | Custom ephemeral port range for the operating system, e.g. `49152-65535`. Note that **the host will restart** if this value is changed, to ensure that all services read the new range. | unset |
| `hostname` | If specified, the machine's hostname will be set to this value. | unset |
| `automatic_reboot_time` | Time of day, in UTC, to reboot when an installed update needs it, e.g. `"22:30"`. Quote it. If unset, the host never reboots by itself. | unset |
| `automatic_reboot_delay_days` | How many days the reboot must have been pending first. | `0` |
