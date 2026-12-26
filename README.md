<a href="https://katyayansharma.in/">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/platform-mobile.svg">
    <img width="100%" src="./assets/platform.svg" alt="Katyayan Sharma | Platform &amp; Data Infrastructure Engineer">
  </picture>
</a>

<p align="center">
  <a href="https://katyayansharma.in/"><strong>Portfolio</strong></a> &nbsp; · &nbsp;
  <a href="https://katyayansharma.in/Katyayan_Sharma_Resume_latest.pdf">Résumé (PDF)</a> &nbsp; · &nbsp;
  <a href="https://katyayansharma.in/consulting/#enquiry">Get in touch</a>
</p>

At work, I keep analytics platforms running for thousands of people. At home, I run Kubernetes on a Raspberry Pi built into a keyboard. In both places, I look for the manual fix I can automate before I have to do it again.

## Experience

I’m currently helping move a server-based MicroStrategy deployment to Strategy Cloud Management Console on **Google Cloud**. Over the past four years, I’ve worked at the following scale.

- **5,000+ users** · Supported MicroStrategy and Tableau users by troubleshooting sign-in issues, failed reports and database connections.
- **60+ servers** · Managed upgrades and resolved incidents across Linux and Windows.
- **10 AWS accounts** · Centralized read access with IAM roles so administrators could check resources from one account.

## Projects

### Aquavault · Cloud provisioning

Oracle Cloud’s Mumbai region often ran out of Arm capacity. Instead of refreshing the console, I used Terraform to define the network and scheduled GitHub Actions to check capacity every 15 minutes, one attempt at a time.

[Repository](https://github.com/shark-2000/aquavault-infra) · [Workflow](https://github.com/shark-2000/aquavault-infra/blob/main/.github/workflows/oci-capacity-retry.yml) · [Run history](https://github.com/shark-2000/aquavault-infra/actions/workflows/oci-capacity-retry.yml)

### Raspberry Pi · Kubernetes homelab

I run Authentik and Nextcloud on a single Raspberry Pi 500+. Argo CD keeps the K3s cluster in sync with Git. With just one node, every reboot is a chance to see which services recover on their own.

## Technology stack

- **Cloud** · AWS, Google Cloud, Oracle Cloud
- **Deployment** · Terraform, GitHub Actions, K3s, Argo CD, Cloudflare Tunnel
- **Automation** · Python, PowerShell, Bash
- **Analytics** · MicroStrategy, Tableau, SQL, PySpark, Databricks, Delta Lake

---

Away from the keyboard, I’m usually taking photos or reading manga.
