# Micheal Breedlove

**Cybersecurity & IT Operations · Fairfield, California**  
U.S. Army veteran studying cybersecurity at Western Governors University.

I manage the culinary farm at PRESS Napa Valley and support the ordering app I built for two restaurant kitchens. In my four-node Windows and Linux lab, I investigate sign-ins, troubleshoot services and test recovery procedures.

[Portfolio](https://www.michealbreedlove.com/) · [One-page résumés](https://www.michealbreedlove.com/resume.html#resumes) · [LinkedIn](https://www.linkedin.com/in/micheal-breedlove/)

## Inside PressFarm.io

[![PressFarm.io chef preview showing Saturday’s delivery date, a search for Bay and the Bay Leaf result.](https://www.michealbreedlove.com/assets/demo/pressfarm-card.jpg?v=6352ffb6c9)](https://www.michealbreedlove.com/press-farm.html#farm-demo)

[Watch the order walkthrough (01:45)](https://www.michealbreedlove.com/press-farm.html#farm-demo) · [Transcript and screenshots](https://www.michealbreedlove.com/assets/demo/press-farm-order.html#screens) · [Farm planning and weekly updates (00:51)](https://www.michealbreedlove.com/assets/demo/press-farm-steps.html)

I built this internal app for [the farm I manage](https://pressfarm.io/about) and the kitchens at PRESS and Understudy. The walkthrough shows how chefs, farm hands and receivers use it. I also show the role settings and compare quarterly and yearly reports.

In the field it took 7–9 seconds to reload the order after checking off a single crop. I changed the app so the checkmark responds immediately. The total advances only after the save succeeds. If the save fails, the checkmark rolls back and the picker can retry.

[Why did eight containers show up as 16?](https://www.michealbreedlove.com/press-farm.html#receiver-check) I checked for real extras, traced a discrepancy to two records for the same delivery and tested how to preserve genuine over-deliveries.

## Investigations and support

- [Which Windows session ended?](https://www.michealbreedlove.com/windows-session-review.html) In this simulated Wazuh case I matched four events by logon ID, checked the two durations in PowerShell and wrote an analyst handoff.
- [Should I escalate this SSH login?](https://www.michealbreedlove.com/auth-log-review.html) Five failures precede a successful sign-in from a different address. I walk through a simulated case and my handoff.
- [When can I close a ticket?](https://github.com/MichealBreedlove/security-toolkit/tree/main/examples/help-desk) I used PowerShell to work through three fictional access requests and test approval and verification rules.
- [Did the DNS server answer?](https://github.com/MichealBreedlove/security-toolkit/tree/main/examples/loopback) Five messages from a controlled loopback exercise show the difference between a timeout and an error response.

## Explore the code

| Project | What to look for |
| --- | --- |
| [Linux authentication logs](https://github.com/MichealBreedlove/security-toolkit/blob/main/scripts/log_analysis.sh) | My Bash script groups failed SSH logins by source address and flags repeated failures for review. The count is a starting point for investigation. |
| [Wazuh monitoring](https://github.com/MichealBreedlove/aegis-cluster-mcp) | I built an integration to check reporting agents and retrieve recent alerts alongside infrastructure health. |
| [Configuration backups](https://github.com/MichealBreedlove/gitops-backup-system/blob/main/docs/restore-fallback.md) | A local recovery test restored the older file in all 20 fallback trials. When both copies failed validation, the current file stayed intact. |
| [Service reliability](https://github.com/MichealBreedlove/sre-reliability-pipeline/blob/main/tests/test_integration.py) | Integration tests cover healthy and degraded services, incident handling and conditions for pausing automation. |

## Inside my four-node lab

[![A Windows coordinator and three Linux workers in my four-node lab.](https://www.michealbreedlove.com/assets/demo/lab-card.jpg)](https://www.michealbreedlove.com/ai-cluster.html#lab-tour)

[Watch the lab tour (01:12)](https://www.michealbreedlove.com/ai-cluster.html#lab-tour) · [Explore the network](https://www.michealbreedlove.com/ai-cluster.html#network-map) · [Review the recovery tests](https://www.michealbreedlove.com/ai-cluster.html#restore)

My inference service slowed from under half a second to over two seconds per request. I traced the slowdown to another process using GPU memory, stopped it and verified that response times recovered. The incident stayed open for 13 minutes.

[Incident report](https://www.michealbreedlove.com/assets/proof/postmortem-example.md) · [Lab architecture](https://www.michealbreedlove.com/ai-cluster.html) · [All projects](https://www.michealbreedlove.com/projects.html)

## Background

- **PRESS Napa Valley.** I built and maintain PRESS Farm with Next.js, TypeScript and Supabase. Both restaurant kitchens use it to order produce, including for the bar and events.
- **U.S. Army.** I attended Signals Intelligence Analyst (35N) training from July 2012 to July 2013. I reclassified before completing the course and served as a Unit Supply Specialist (92Y) from August 2013 to October 2015. As the brigade’s sole armorer, I managed weapons accountability, access controls and inventory records.
- **Education.** B.S. in Cybersecurity and Information Assurance at WGU, in progress. I earned CompTIA Tech+ and am studying for A+. Security+ is planned through my degree program.

## Tools I use

- Monitoring and networking — Wazuh, Prometheus, Grafana, OPNsense, VLANs
- Systems and storage — Windows, Linux, Proxmox, TrueNAS, ZFS
- Automation — Python, Bash, PowerShell, Ansible, GitHub Actions

I’m interested in security operations, IT operations and application support in Northern California or remotely. [Email me](mailto:mikejohnbreedlove@gmail.com).
