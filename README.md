[![Katyayan Sharma | Platform & Data Infrastructure Engineer](./assets/platform.svg)](https://katyayansharma.in/)

<p align="center">
  <a href="https://katyayansharma.in/"><strong>Explore my portfolio</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/shark-2000/aquavault-infra">Browse Aquavault</a> &nbsp; · &nbsp;
  <a href="https://katyayansharma.in/consulting/#enquiry">Get in touch</a>
</p>

At work, I help keep analytics platforms running for thousands of people. At home, I run Kubernetes on a Raspberry Pi built into a keyboard.

My favourite part of both jobs is finding something I’ve had to fix twice and writing the automation that saves me a third trip.

## What happens when the cloud runs out of servers?

I wanted an Arm instance in Oracle Cloud’s Mumbai region for **Aquavault**, my homelab project. Capacity was scarce, and checking the console by hand got old quickly.

I used **Terraform** to set up the network and **GitHub Actions** to schedule a capacity check every 15 minutes. The workflow runs one attempt at a time. You can follow each attempt in the run history.

[Read the workflow](https://github.com/shark-2000/aquavault-infra/blob/main/.github/workflows/oci-capacity-retry.yml) · [See recent runs](https://github.com/shark-2000/aquavault-infra/actions/workflows/oci-capacity-retry.yml)

**Back on the Pi**, I run Authentik and Nextcloud on a single K3s node. When I change a deployment in Git, Argo CD brings the cluster into sync. With one node, I get a very honest test of what comes back after a reboot.

## Four years in platform operations

| Scale | What I worked on |
| --- | --- |
| **5,000+ users** | Supported MicroStrategy and Tableau, tracing failed reports back to job schedules, sign-in issues and database connections. |
| **60+ servers** | Managed upgrades and troubleshooting across Linux and Windows. |
| **10 AWS accounts** | Centralized read access through IAM roles so administrators could check resources from one account. |

**Now** I'm helping move a server-based MicroStrategy deployment to Strategy Cloud Management Console on Google Cloud.

<details>
<summary><strong>Tools I use</strong></summary>

- **Automation** · Python, PowerShell, Bash, Terraform, GitHub Actions
- **Infrastructure** · AWS, Google Cloud, Oracle Cloud, K3s, Argo CD, Cloudflare Tunnel
- **Data and analytics** · SQL, PySpark, Databricks, Delta Lake, Tableau, MicroStrategy

</details>

---

Away from the keyboard, I’m usually taking photos or reading manga. If you run a homelab too, [tell me what you’ve automated](https://katyayansharma.in/consulting/#enquiry).
