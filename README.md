# Micheal Breedlove

**SOC analyst candidate in Fairfield, California**  
U.S. Army veteran studying cybersecurity at Western Governors University.

I build tools to help people make decisions. At PRESS Napa Valley, I manage the culinary farm and built the app two kitchens use to check quantities and order produce. In my four-node Windows and Linux lab, I work on log analysis, monitoring and recovery.

[Portfolio](https://www.michealbreedlove.com/) · [Résumé PDF](https://www.michealbreedlove.com/assets/Micheal-Breedlove-Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/micheal-breedlove/)

## Two work samples

- [Investigating SSH sign-ins](https://www.michealbreedlove.com/auth-log-review.html) — a simulated case with five failed sign-ins, a success from another address and my handoff notes.
- [PRESS Farm](https://www.michealbreedlove.com/press-farm.html) — how I built and run an ordering app used by two restaurant kitchens.

## Explore the code

| Project | What to look for |
| --- | --- |
| [Linux authentication logs](https://github.com/MichealBreedlove/security-toolkit/blob/main/scripts/log_analysis.sh) | My Bash script groups failed SSH logins by source address and flags repeated failures for review. The count is a starting point for investigation. |
| [Wazuh monitoring](https://github.com/MichealBreedlove/aegis-cluster-mcp) | I built an integration to check reporting agents and retrieve recent alerts alongside infrastructure health. |
| [Configuration backups](https://github.com/MichealBreedlove/gitops-backup-system/blob/main/.github/workflows/secret-scan.yml) | See the GitHub Actions checks for credential patterns on pushes and pull requests. |
| [Service reliability](https://github.com/MichealBreedlove/sre-reliability-pipeline/blob/main/tests/test_integration.py) | Integration tests cover healthy and degraded services, incident handling and conditions for pausing automation. |

## One lab incident

My inference service slowed from under half a second to over two seconds per request. I traced the slowdown to another process using GPU memory, stopped it and verified that response times recovered. The incident stayed open for 13 minutes.

[Incident report](https://www.michealbreedlove.com/assets/proof/postmortem-example.md) · [Lab architecture](https://www.michealbreedlove.com/ai-cluster.html) · [All projects](https://www.michealbreedlove.com/projects.html)

## Background

- **PRESS Napa Valley.** I built and maintain PRESS Farm with Next.js, TypeScript and Supabase. It supports ordering for PRESS, Understudy, PRESS Bar and Events.
- **U.S. Army.** I attended Signals Intelligence Analyst (35N) training from July 2012 to July 2013. I reclassified before completing the course and served as a Unit Supply Specialist (92Y) from August 2013 to October 2015. As the brigade’s sole armorer, I managed weapons accountability, access controls and inventory records.
- **Education.** B.S. in Cybersecurity and Information Assurance at WGU, in progress. I earned CompTIA Tech+ and am studying for A+. Security+ is planned through my degree program.

## Tools I use

- Monitoring and networking — Wazuh, Prometheus, Grafana, OPNsense, VLANs
- Systems and storage — Windows, Linux, Proxmox, TrueNAS, ZFS
- Automation — Python, Bash, PowerShell, Ansible, GitHub Actions

I'm open to security operations and IT operations opportunities in Northern California or remote. [Email me](mailto:mikejohnbreedlove@gmail.com).
