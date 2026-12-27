# Secure 2-Tier Web Application on Google Cloud

A public web server and a private database server, separated by subnets and firewall rules. This is an Infrastructure as a Service (IaaS) lab.

## Architecture

```
Internet
   |  HTTP (80)
vm-web-01   snet-web 10.0.1.0/24   external + internal IP
   |  TCP 3306 and ping only
vm-db-01    snet-db  10.0.2.0/24   internal IP 10.0.2.4 only
```

## Build steps

1. Create a project and enable the Compute Engine and Identity-Aware Proxy APIs.
2. Create the custom VPC `vpc-lab02` with `snet-web` and `snet-db` in `us-east1`.
3. Create `vm-web-01` (e2-micro, network tag `web`) in `snet-web`.
4. Create `vm-db-01` (e2-micro, network tag `db`) in `snet-db` with no external IP.
5. Add the firewall rules below.
6. Connect from Cloud Shell and install Nginx:

```bash
gcloud compute ssh vm-web-01 --zone=us-east1-b --tunnel-through-iap
sudo apt update && sudo apt install -y nginx iputils-ping
```

No database software is installed; port 3306 is prepared for one.

### Subnets
![Subnets in vpc-lab02](subnets.png)

### Virtual machines
![vm-db-01 has no external IP](vm-instances.png)

## Firewall rules

| Rule | Source | Target tag | Allows |
|---|---|---|---|
| allow-iap-ssh | 35.235.240.0/20 | web | TCP 22 |
| allow-web-http | 0.0.0.0/0 | web | TCP 80 |
| allow-web-subnet-to-db | 10.0.1.0/24 | db | TCP 3306, ICMP |

![Firewall rules](firewall-rules.png)

## Testing

### Web server is reachable
![Nginx welcome page](nginx.png)

### Database: blocked, then allowed
From `vm-web-01`, `ping -c 4 10.0.2.4` had 100% packet loss before the database rule and 0% after it.

![Ping before and after the firewall rule](ping-before-after.png)

## What I learned

- **Verify where a server lands.** My first database VM was created on the default network with a public IP. I deleted it and recreated it in `snet-db` with no external IP.
- **A custom VPC blocks incoming traffic** until a rule allows it.

## Cleanup

Shut down the lab project, or delete the VMs and disks, firewall rules and VPC.
