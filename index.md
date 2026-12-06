---
layout: default
---

# naosinfosec.com

Welcome! This is my personal notebook on offensive security and ethical hacking. Here I collect write-ups of the HackTheBox machines I solve, along with notes on the tools and commands I use along the way.

Everything here is for educational purposes and authorized environments only.

<!-- Both lists are generated automatically from the .md files in each folder, newest first -->

## HackTheBox

{% assign htb = site.pages | where_exp: "p", "p.path contains 'hackthebox/'" | sort: "date" | reverse %}
{% for p in htb %}- [{{ p.title }}]({{ p.url | relative_url }})
{% endfor %}

## Tools

{% assign tools = site.pages | where_exp: "p", "p.path contains 'tools/'" | sort: "date" | reverse %}
{% for p in tools %}- [{{ p.title }}]({{ p.url | relative_url }})
{% endfor %}
