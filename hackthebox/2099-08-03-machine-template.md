---
title: HTB <Machine>
date: 2099-08-03 20:55:00 +0800
categories: [HackTheBox]
tags: []
pin: false
author: GRX6
layout: post
---

# <Machine>

![<Machine>](<avatar_url>)

| Field      | Value                                   |
| ---------- | --------------------------------------- |
| Platform   | HackTheBox                              |
| OS         | <Linux / Windows>                       |
| Difficulty | <Very Easy / Easy / Medium / Hard>      |
| IP         | <ip_of_the_machine>                     |
| Key skills | <e.g. SNMP enumeration, CUPS file read> |

## Summary

A short overview of the whole attack path, written once the machine is finished, so the reader knows what to expect before going into the details.

<!-- 2-4 lines: entry point -> foothold -> privilege escalation -->

## Reconnaissance / Intelligence gathering

Reconnaissance is the passive phase of the assessment: we collect information about the target from public sources without interacting with it directly. The purpose is to understand what we are facing (technologies, names, domains, possible themes) and to guide the active phases that follow.

On HackTheBox there is little public information available, so this phase is usually limited to the machine name, its avatar and any hints in its description.

<!-- Ideas obtained from the name, description or avatar -->

## Scanning and enumeration

Scanning is the first active phase: we interact with the target to discover which hosts are alive, which ports are open and which services and versions are running on them. Enumeration goes one step further and extracts as much detail as possible from each service (users, shares, directories, banners, configurations) to identify a possible attack vector.

### Setup

Before scanning, we define the target variables and add the machine to our hosts file so it can be reached by name.

```console
TARGET=<ip_of_the_machine>
echo "$TARGET <machine>.htb" | sudo tee -a /etc/hosts
```

<!-- Connectivity check (ping, TTL to guess the OS...) -->

### Port scanning

The goal of port scanning is to get the full list of open ports, both TCP and UDP, and to identify the service and version behind each one. Versions matter because they can be matched against known vulnerabilities later.

<!-- Commands launched (nmap, rustscan...), flags used and why -->

```console

```

<!-- Relevant output and what it tells us -->

### Service enumeration

With the open ports identified, each service is examined in detail. The purpose is to find misconfigurations, exposed information, default credentials or vulnerable versions that give us a way in. Add one subsection per service.

#### <Service / port>

<!-- What the service is, commands used against it and findings -->

```console

```

## Vulnerability analysis

In this phase we put together the findings from enumeration and look for weaknesses that can be exploited: public exploits for the detected versions, logic flaws, weak credentials or sensitive information disclosed. The purpose is to choose the most promising attack vector and understand why it works.

<!-- searchsploit, CVEs, references and the reasoning behind the chosen vector -->

## Gaining access (foothold)

Here we exploit the chosen vulnerability to obtain our first access to the system, usually as a low privileged user. The goal is to get a shell (ideally an interactive and stable one) from which to continue working.

<!-- Exploit steps, payloads, listeners, reverse shell -->

```console

```

### Shell stabilization

A raw reverse shell is fragile and uncomfortable (no tab completion, Ctrl+C kills it). We upgrade it to a fully interactive TTY.

```console
script /dev/null -c bash
# Ctrl+Z
stty raw -echo; fg
reset xterm
export TERM=xterm SHELL=bash
stty rows <rows> columns <columns>
```

### User flag

```console

```

## Internal reconnaissance

Once inside, we enumerate the system from the inside to understand where we are and how to move forward: current user and groups, other users, running processes, internal services listening only on localhost, scheduled tasks, SUID binaries, sudo permissions, interesting files and credentials.

<!-- Commands (id, sudo -l, ps aux, netstat/ss, linpeas...) and findings -->

```console

```

## Privilege escalation / lateral movement

Privilege escalation is the process of moving from our current user to one with higher privileges, ideally root or Administrator. Lateral movement means pivoting to another user or host when a direct escalation is not possible. The purpose is to obtain full control of the target.

<!-- Vector used, why it works and steps followed -->

```console

```

### Root flag

```console

```

## Maintaining access

In a real engagement, persistence ensures we can return to the compromised system without repeating the exploitation (SSH keys, new users, scheduled tasks, services). On HackTheBox this is not needed.

## Covering tracks

In a real engagement, the attacker would remove evidence of the intrusion (logs, uploaded tools, created accounts). In an authorized pentest, instead, every change is documented and reverted. On HackTheBox this is not needed.

## Lessons learned

Key takeaways from the machine: new techniques or tools, mistakes made along the way and, from a defensive point of view, how the vulnerabilities could have been prevented.

<!-- Takeaways and mitigations -->

## References

<!-- Links to exploits, CVEs, articles and tools used -->

-
