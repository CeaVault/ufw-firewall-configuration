# Task 2: Basic Firewall Configuration with UFW

## Objective
Set up and configure a basic firewall on a Linux VM using UFW (Uncomplicated Firewall), applying rules to allow and deny specific types of traffic, then verify and test that the rules actually work.

---

## What is a Firewall?

A firewall is a security control that monitors and filters incoming and outgoing network traffic based on a defined set of rules. It sits between a machine (or network) and the outside world, deciding which connections are allowed through and which are blocked.

UFW (Uncomplicated Firewall) is a user-friendly front end for `iptables` on Linux — it lets you manage firewall rules with simple, readable commands (`allow`, `deny`) instead of writing raw iptables syntax directly.

## Why Firewall Configuration Matters

- **Reduces attack surface** — a firewall only allows traffic that's explicitly needed, so services you didn't intend to expose stay unreachable.
- **First line of defense** — even if a service has a vulnerability, if the firewall blocks access to that port from outside, the vulnerability is much harder to reach.
- **Enforces intent** — a firewall ruleset is a written record of "this is what should be reachable on this machine, and nothing else."
- **Default-deny mindset** — good firewall practice starts from denying everything and explicitly allowing only what's needed, rather than allowing everything and trying to block the bad stuff after the fact.

## Ethical Use Guidelines

This configuration was applied only to a personal, isolated lab VM under my own control. Firewall changes should always be tested in a non-production environment first — an incorrect rule (like blocking SSH before allowing it) can lock you out of a remote machine entirely.

---

## Environment

- **Host OS:** Windows (VirtualBox)
- **VM:** Kali Linux
- **Network mode:** VirtualBox NAT (default adapter)

## Installation

```bash
sudo apt update
sudo apt install ufw -y
```

## Rules Applied

| Rule | Command | Purpose |
|---|---|---|
| Enable UFW | `sudo ufw enable` | Turns the firewall on so rules take effect |
| Allow SSH | `sudo ufw allow ssh` | Keeps remote management access open — critical to configure *before* denying other traffic, to avoid locking yourself out |
| Deny HTTP | `sudo ufw deny http` | Blocks unencrypted web traffic (port 80) — not needed on this host and traffic would be sent in plaintext |
| Allow HTTPS | `sudo ufw allow https` | Permits encrypted web traffic (port 443) if this machine ever needs to serve or reach HTTPS content |
| Deny FTP | `sudo ufw deny 21/tcp` | Blocks port 21 — FTP is a legacy protocol that transmits credentials and data unencrypted, and should not be exposed |

All rules are applied automatically, in order, by [`ufw_configuration.sh`](./ufw_configuration.sh).

## Why These Specific Rules

The set follows a simple logic: **allow only what's necessary, and explicitly block what's risky and unnecessary.**

- SSH stays open because it's the only way to remotely manage this VM, and it's encrypted by design.
- HTTP is denied rather than left default, because plaintext web traffic has no place being accepted on a machine that isn't intentionally running a public web service.
- HTTPS is allowed as the secure alternative — if this machine does need to serve or reach web content, it should only do so encrypted.
- FTP is denied because it's one of the most commonly cited "should never be exposed" legacy protocols — it sends login credentials in cleartext, and SFTP/SCP over SSH (already allowed) are strictly better alternatives.

## Verifying the Rules

```bash
sudo ufw status verbose
```
Screenshot: [`screenshots/ufw_status.png`](./screenshots/ufw_status.png)

## Testing That Denied Traffic Is Actually Blocked

To confirm UFW wasn't just accepting the rule syntax but actually enforcing it, I started a temporary listener on the denied port (80) and attempted to connect to it — first using localhost, then using the VM's own real IP address:

```bash
# Terminal 1 - start a listener on the denied port (80)
sudo python3 -m http.server 80

# Terminal 2 - attempt to connect
curl http://127.0.0.1:80
curl http://10.0.2.15:80
```

**Result:** Both requests returned `200 OK` — the traffic was *not* blocked, despite `ufw status verbose` clearly showing `80/tcp DENY IN`.

**Investigation:** This isn't a misconfiguration. When a machine sends traffic to its own IP address (whether via `127.0.0.1` or its actual assigned IP), Linux routes that traffic internally over the **loopback interface** rather than out through the real network interface (`eth0`). UFW — like most host-based firewalls — has a built-in exemption for loopback traffic, because blocking `lo` would break a large number of normal local processes that rely on it. This means testing "from the machine, to itself" bypasses the firewall's filtering logic entirely, regardless of which port or IP is used.

**Conclusion:** The rule itself is correctly configured and verified active (see `ufw status verbose` output above). It would correctly block incoming traffic on port 80 from an external host or a separate machine on the network. Same-host loopback testing, however, is not a valid method for proving that — a correct test requires traffic originating from a genuinely separate network path (e.g. a second VM, or a host machine reaching the VM through VirtualBox port forwarding). This is a known limitation of single-VM lab testing rather than a firewall failure.

Screenshots:
- [`screenshots/ufw_status.png`](./screenshots/ufw_status.png) — rules verified active
- [`screenshots/ufw_test_loopback.png`](./screenshots/ufw_test_loopback.png) — loopback test showing 200 OK despite the deny rule, illustrating the loopback exemption described above

## Files in This Folder

- `README.md` — this file
- `ufw_configuration.sh` — runnable script that applies all rules in sequence
- `screenshots/` — verification and testing screenshots

## Key Takeaways

The most valuable part of this task wasn't applying the rules — that's a single command each — it was the testing phase, which surfaced a real gap between "the rule exists" and "the rule is doing what I assume it's doing." Initially, testing from the VM against itself made it look like UFW wasn't working at all, since HTTP requests kept succeeding despite an active deny rule. Digging into *why* revealed that same-host traffic bypasses host-based firewalls via the loopback interface — a distinction that matters in real environments too, since it means firewall testing should always be validated from an external vantage point, not just locally on the host being configured. If I were hardening a real production server, I'd treat `ufw status verbose` as necessary but not sufficient evidence a rule works, and always confirm with an external scan or a second machine.
