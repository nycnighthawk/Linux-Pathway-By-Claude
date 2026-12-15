# Lab: a power fencing design review

You are reviewing the fencing plan for a two-node cluster (`node1`, `node2`). Each server has an onboard management controller (BMC) that is powered from the same feed as the server, and the room has one switched power distribution unit (PDU) on a different feed. `setup` writes `fencing-plan.txt` with `?` in every field. Replace each `?` with the right answer. No hardware is needed; the grader reads the file.

## Fields

| Field | What to decide |
|---|---|
| `primary_device`, `second_device` | device type: `bmc`, `switched_pdu`, `ssh_login`, `watchdog` |
| `primary_shares_power_with_node`, `second_device_independent_feed` | `yes` or `no` |
| `management_network` | `separate_from_cluster_link` or `same_as_cluster_link` |
| `ssh_login_device_in_production` | `never` or `allowed` |
| `level1`, `level2` | which device is tried first and second |
| `dual_psu_outlets_same_level` | `yes` or `no` for a server with two PDU outlets |
| `two_node_delay_on` | `node_to_sacrifice` or `node_to_keep` |
| `test_device_command` | the command that tests the device on demand |
| `test_real_failure` | `cut_cluster_link_or_block_corosync` or `read_the_config` |
| `bad_test` | the test the documentation advises against, `local_interface_down_only` |
| `credentials_rotation_in_runbook`, `monitor_fence_device` | `yes` or `no` |
| `retest_interval_months` | an integer from 1 to 6 |
| `sbd_watchdog_timeout_seconds`, `sbd_stonith_watchdog_timeout_seconds` | for a fallback watchdog level with a quorum device: integers that respect the 30 s sync timeout and the doubling rule |

## Grade it

```bash
mkdir -p ~/lab && cd ~/lab && LAB_DIR=$PWD /path/to/repo/labs/LNX-309/power-fencing-plan/setup
# ...edit fencing-plan.txt...
LAB_DIR=$PWD /path/to/repo/labs/LNX-309/power-fencing-plan/check
```

## Notes

- Reading material: [the lesson](lesson:LNX-309-T06). Afterwards, try [the quiz](quiz:LNX-309-T06).

## Tested result (two-node live test)

The `node_to_keep` answer was confirmed on a live two-node cluster (Debian 12 guests under KVM, Pacemaker 2.1.5, corosync 3, pcs 0.11.5, 1 GB RAM each). Each node had its own stonith device; the cluster link was cut at both ends while the nodes could still reach the fencing path.

| Round | `pcmk_delay_base=10s` on | Result after the link was cut |
|---|---|---|
| A | the device that fences `node1` | `node1` fenced `node2` about 8 s after the cut; `node1` survived. The request for `node1` was held back by the delay. |
| B | the device that fences `node2` | `node2` fenced `node1` about 7 s after the cut; `node2` survived. |

In both rounds the node that survived was the one whose own fencing device carried the delay. The delay belongs on the device that fences the node you want to keep. Limits of the test: the fence agent was a small test agent that hard-powers off a guest, not a real BMC or PDU agent; the delay itself is applied by Pacemaker's fencer and does not depend on the agent.
