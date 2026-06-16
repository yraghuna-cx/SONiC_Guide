# Converting QEMU/KVM SONiC (`sonic-vs.img.gz`) into a Containerlab-Usable Docker Image

> **Goal:** Take the community SONiC virtual-machine artifact (`sonic-vs.img.gz`) and wrap it into a Docker image that **containerlab** can launch as `kind: sonic-vm`, giving you a near-real SONiC switch in your virtual lab.

---

## Table of Contents

- [Overview](#overview)
  - [Two Flavors of SONiC in a Virtual Environment](#two-flavors-of-sonic-in-a-virtual-environment)
  - [What the Wrapper Image Actually Contains](#what-the-wrapper-image-actually-contains)
- [Prerequisites](#prerequisites)
- [Step-by-Step: Convert `sonic-vs.img.gz` → Clab-Usable Image](#step-by-step-convert-sonic-vsimggz--clab-usable-image)
  - [Step 1 — Download the Community SONiC-VS VM Image](#step-1--download-the-community-sonic-vs-vm-image)
    - [Step 1.1 — Pick a Pipeline](#step-11--pick-a-pipeline)
    - [Step 1.2 — Create a Directory for the Image](#step-12--create-a-directory-for-the-image)
    - [Step 1.3 — Download the VM Image Artifact](#step-13--download-the-vm-image-artifact)
    - [Step 1.4 — Verify the Downloaded File Size](#step-14--verify-the-downloaded-file-size)
  - [Step 2 — Clone the vrnetlab Repository](#step-2--clone-the-vrnetlab-repository)
  - [Step 3 — Decompress and Rename the Image](#step-3--decompress-and-rename-the-image)
  - [Step 4 — Build the Wrapper Docker Image](#step-4--build-the-wrapper-docker-image)
  - [Step 5 — Verify the Built Image](#step-5--verify-the-built-image)
  - [Step 6 — Reference It in a `clab` Topology](#step-6--reference-it-in-a-clab-topology)
  - [Step 7 — Deploy and Access](#step-7--deploy-and-access)
- [Post-Deploy Verification](#post-deploy-verification)
  - [From the Host](#from-the-host)
  - [From Inside a SONiC Node](#from-inside-a-sonic-node)
- [Key Differences vs. the `sonic-vs` Container Path](#key-differences-vs-the-sonic-vs-container-path)
- [When to Use Which](#when-to-use-which)
- [Cleanup / Teardown](#cleanup--teardown)
- [References](#references)

---

## Overview

### Two Flavors of SONiC in a Virtual Environment

| Artifact | Image Type | `clab` Kind | How to Load |
|---|---|---|---|
| `docker-sonic-vs.gz` | Docker image | `sonic-vs` | `docker load -i …` |
| `sonic-vs.img.gz` | KVM/QEMU `.qcow2` | `sonic-vm` | Build a wrapper container with **vrnetlab** |

The **VM flavor** boots a real SONiC VM under QEMU/KVM inside a launcher container. It is closer to a real switch (full SONiC stack, persistent state, SSH on `eth0`), but it requires **nested KVM** on the host.

> **Important:** `sonic-vs.img.gz` is **not** a Docker image — it is a **KVM/QEMU disk image**. You cannot `docker load` it. To use it with containerlab, you must wrap it into a Docker container using the **`vrnetlab/sonic`** recipe, after which it runs as `kind: sonic-vm` (a different kind than the `docker-sonic-vs.gz` artifact, which is `kind: sonic-vs`).

### What the Wrapper Image Actually Contains

The resulting image is **not** SONiC itself — it is a **QEMU launcher container**:

```
┌─────────────────────────────────────────────────────┐
│ Container: vrnetlab/sonic_sonic-vs:202511           │
│                                                     │
│  /sonic-vs-202511.qcow2   ← your KVM disk           │
│  /launch.py               ← starts QEMU             │
│  /healthcheck.py          ← reports VM readiness    │
│  qemu-kvm + iproute2 + socat + sshpass              │
│                                                     │
│  ENTRYPOINT = /launch.py                            │
│   └─→ qemu-system-x86_64 -enable-kvm \              │
│        -hda /sonic-vs-202511.qcow2 \                │
│        -m 4096 -smp 2 \                             │
│        + virtual NICs wired to container eth1+      │
└─────────────────────────────────────────────────────┘
```

When containerlab starts this container, `launch.py` invokes **QEMU/KVM inside the container** and boots the qcow2 as a real VM. That is why `/dev/kvm` on the host (nested virtualization) is required.

This also explains the **5.91 GB image size** seen in `docker images`: the 5.67 GB qcow2 + Debian base + QEMU tooling. Compare to the plain container variant `docker-sonic-vs:202511` at only **809 MB** — the VM flavor is ~7× larger because it carries the entire SONiC disk image inside the container layer.

---

## Prerequisites

Before you begin, make sure your host meets the following requirements:

| Requirement | Why | How to Verify |
|---|---|---|
| **Linux host** (Ubuntu 22.04+ recommended) | vrnetlab + nested KVM | `uname -a` |
| **Docker Engine 20.10+** | Build & run the wrapper image | `docker --version` |
| **containerlab 0.50+** | `kind: sonic-vm` support | `clab version` |
| **`/dev/kvm` accessible** | Nested virtualization for QEMU | `ls -l /dev/kvm` |
| **KVM enabled in BIOS / hypervisor** | Required by QEMU `-enable-kvm` | `kvm-ok` or `egrep -c '(vmx\|svm)' /proc/cpuinfo` (must be > 0) |
| **~8 GB free disk** | qcow2 + wrapper image layers | `df -h ~` |
| **~4 GB RAM per node** | Each VM runs with 4 GB by default | `free -h` |
| **`make`, `git`, `wget`, `gunzip`** | Build tooling | `which make git wget gunzip` |

>  **Running on a cloud VM?** You must use an instance type that exposes nested virtualization (e.g. AWS `*.metal`, GCP with `--enable-nested-virtualization`, Azure Dv3/Ev3+). Without `/dev/kvm`, QEMU will fall back to TCG emulation and SONiC will take many minutes to boot — if it boots at all.

---

## Step-by-Step: Convert `sonic-vs.img.gz` → Clab-Usable Image

### Step 1 — Download the Community SONiC-VS VM Image

> **Optional** — skip this step if you already have a local `sonic-vs.img.gz` file.

#### Step 1.1 — Pick a Pipeline

1. Open the pipelines list: <https://sonic-build.azurewebsites.net/ui/sonic/pipelines>
2. Scroll to the bottom where the **vs** platform is listed.
3. Pick a branch name (e.g. `202511`) and click **Build History**.
4. Choose the latest successful build and click **Artifacts**.
5. Drill into the artifact and locate the link for **`target/sonic-vs.img.gz`** (the VM instance image).


#### Step 1.2 — Create a Directory for the Image

```bash
mkdir -p ~/sonic-vs && cd ~/sonic-vs
```

#### Step 1.3 — Download the VM Image Artifact

Download the **raw VM image** using `wget`:

```bash
wget "https://sonic-build.azurewebsites.net/api/sonic/artifacts?branchName=202511&platform=vs&target=target%2Fsonic-vs.img.gz" -O sonic-vs.img.gz
```

**Expected Output**

```
--2026-06-09 19:46:19--  https://sonic-build.azurewebsites.net/api/sonic/artifacts?branchName=202511&platform=vs&target=target%2Fsonic-vs.img.gz
...
Length: 1866724576 (1.7G) [application/octet-stream]
Saving to: ‘sonic-vs.img.gz’

sonic-vs.img.gz              100%[===================>]   1.74G  24.1MB/s    in 73s

2026-06-09 19:47:34 (24.2 MB/s) - ‘sonic-vs.img.gz’ saved [1866724576/1866724576]
```

#### Step 1.4 — Verify the Downloaded File Size

```bash
ls -lh
```

**Expected Output**

```
-rw-rw-r-- 1 ubuntu ubuntu 1.8G Jun  9 19:47 sonic-vs.img.gz
```

**Observation**

- The raw VM image is ~1.8 GB compressed — used for KVM-based labs.

---
### Step 2 — Clone the vrnetlab Repository

Containerlab uses the **vrnetlab** project to wrap VM-based network OSes (SONiC) as Docker images. The recipe lives under the `sonic/` directory.

```bash
cd ~
# Canonical (recommended):
git clone https://github.com/srl-labs/vrnetlab.git
# Legacy (still works via redirect):
# git clone https://github.com/hellt/vrnetlab.git

cd vrnetlab/sonic
ls
```

**Expected Output**

```
Makefile  README.md  docker/
```

---

### Step 3 — Decompress and Rename the Image

The Makefile expects the file to be named `sonic-vs-<VERSION>.qcow2` in this directory.

```bash
# Copy the downloaded image into the build directory
cp ~/sonic-vs/sonic-vs.img.gz .

# Decompress it (produces sonic-vs.img)
gunzip sonic-vs.img.gz

# List files
ls -al
```

**Expected Output**

```
drwxrwxr-x  3 ubuntu ubuntu       4096 Jun  9 19:57 .
drwxrwxr-x 25 ubuntu ubuntu       4096 Jun  9 19:54 ..
-rw-rw-r--  1 ubuntu ubuntu        269 Jun  9 19:54 Makefile
-rw-rw-r--  1 ubuntu ubuntu       1305 Jun  9 19:54 README.md
drwxrwxr-x  2 ubuntu ubuntu       4096 Jun  9 19:54 docker
-rw-rw-r--  1 ubuntu ubuntu 5667618816 Jun  9 19:47 sonic-vs.img
```

Rename to the format the Makefile expects:

```bash
mv sonic-vs.img sonic-vs-202511.qcow2
```

> **Version tag matters:** The number you choose here (`202511`) becomes the Docker image tag in Step 5 (`vrnetlab/vr-sonic:202511`). Keep it aligned with the SONiC branch you downloaded so you can track which release you're running.

---

### Step 4 — Build the Wrapper Docker Image

```bash
make
```

This builds a Docker image that bundles QEMU + bootstrap scripts + your qcow2 image.

> The build takes a few minutes — it pulls a base image, installs QEMU, and bakes the qcow2 in as a layer. Expect ~5–10 minutes on a typical lab host.

---

### Step 5 — Verify the Built Image

```bash
docker images | grep vr-sonic
```

**Expected Output**

```
vrnetlab/vr-sonic  202511    2e39661fa220   19 hours ago   5.91GB
```

> If you see the tag, the wrapper image is ready to use. If `docker images` returns nothing, re-check the build output for errors (commonly: missing `qemu-system-x86`, network failures pulling the base image, or insufficient disk space).

---

### Step 6 — Reference It in a `clab` Topology

Use **`kind: sonic-vm`** and point `image:` at the tag you just built. The following is an example of a 2×2 Clos topology:

Create `topology-sonic-vm.clab.yaml`:

```yaml
name: sonic-vm-lab

topology:
  kinds:
    sonic-vm:
      image: vrnetlab/vr-sonic:202511

  nodes:
    leaf1:
      kind: sonic-vm
    leaf2:
      kind: sonic-vm
    spine1:
      kind: sonic-vm
    spine2:
      kind: sonic-vm

  links:
    - endpoints: ["leaf1:eth1", "spine1:eth1"]
    - endpoints: ["leaf1:eth2", "spine2:eth1"]
    - endpoints: ["leaf2:eth1", "spine1:eth2"]
    - endpoints: ["leaf2:eth2", "spine2:eth2"]
```

> **Port mapping:** In `sonic-vm`, container `eth1` maps to SONiC `Ethernet0`, `eth2` → `Ethernet4`, `eth3` → `Ethernet8`, and so on (stride of 4). Plan your `links:` accordingly.

---

### Step 7 — Deploy and Access

Deploy the topology:

```bash
sudo clab deploy -t topology-sonic-vm.clab.yaml
```

After approximately **60 seconds**, the VMs will have booted. Connect via SSH using the default credentials (`admin` / `admin`):

```bash
ssh admin@leaf1
```

Once inside, you have the full SONiC CLI:

```bash
admin@sonic:~$ show version
admin@sonic:~$ vtysh
```

---

## Post-Deploy Verification

Once the lab is up, run a quick sanity check on each node to confirm SONiC came up cleanly.

### From the Host

```bash
# Confirm all containers are running and healthy
sudo clab inspect -t topology-sonic-vm.clab.yaml

# Tail the launcher container logs (useful while the VM is booting)
docker logs -f leaf1
```

### From Inside a SONiC Node

After `ssh admin@leaf1`:

```bash
# Version & build
show version

# Interface state
show interfaces status

# BGP summary (FRR)
show ip bgp summary
# or via vtysh:
vtysh -c "show ip bgp summary"

# Docker container health inside SONiC
docker ps

# Critical services
systemctl status swss syncd bgp
```

> A healthy node shows `Active: active (running)` for `swss`, `syncd`, and `bgp`, and `show interfaces status` lists the `Ethernet*` data ports plus `eth0` for management.

---

## Key Differences vs. the `sonic-vs` Container Path

| Aspect | `sonic-vs` (container) | `sonic-vm` (VM via vrnetlab) |
|---|---|---|
| **Source artifact** | `docker-sonic-vs.gz` | `sonic-vs.img.gz` |
| **Build step** | `docker load` | `make` in `vrnetlab/sonic` |
| **Boot time** | seconds | ~60 seconds |
| **Access** | `docker exec -it leaf1 bash` | `ssh admin@clab-<lab>-leaf1` (admin/admin) |
| **Data port mapping** | `eth1` → `Ethernet0`, `eth2` → `Ethernet4`… | same (`eth1` → `Ethernet0`, +4 each) |
| **Host requirements** | Docker only | Docker **+ `/dev/kvm` (nested virt)** |
| **Startup config** | manual `config` commands | `startup-config:` mounted at `/etc/sonic/config_db.json` |
| **`clab exec` runs in** | the SONiC container itself | the *launcher* container (NOT the VM) — use SSH for SONiC commands |
| **RAM per node** | ~300 MB | ~4 GB |
| **CPU per node** | shared | 2 vCPU dedicated |
| **Closeness to real switch** | partial (no real syncd VM) | high (full SONiC stack as it ships) |

---

## When to Use Which

- **Use `sonic-vs` (container)** for: quick BGP/FRR/control-plane labs, CI pipelines, low-resource environments, and schematic correctness of configs.
- **Use `sonic-vm` (VM)** for: image-version-specific testing, upgrade rehearsals, anything touching `syncd` / platform / kernel behavior, and validating `config_db.json` as it would load on a real box.

---

## Cleanup / Teardown

When you're done with the lab, tear it down cleanly so you don't leave QEMU processes or bridge interfaces behind:

```bash
# Destroy the lab (stops & removes all node containers + links)
sudo clab destroy -t topology-sonic-vm.clab.yaml --cleanup

# Confirm no containers remain
docker ps -a | grep clab-sonic-vm-lab

# Optional: reclaim disk by removing the wrapper image
docker rmi vrnetlab/vr-sonic:202511

# Optional: remove the downloaded qcow2 and build artifacts
rm -rf ~/sonic-vs ~/vrnetlab/sonic/sonic-vs-202511.qcow2
```

> The `--cleanup` flag also removes the lab directory created by `clab deploy` (containing per-node startup configs and logs). Omit it if you want to preserve those for post-mortem analysis.

---

## References

- **Containerlab — `sonic-vm` kind:** <https://containerlab.dev/manual/kinds/sonic-vm/>
- **Containerlab — `sonic-vs` kind:** <https://containerlab.dev/manual/kinds/sonic-vs/>
- **vrnetlab SONiC recipe (srl-labs fork):** <https://github.com/srl-labs/vrnetlab/tree/master/sonic>
- **SONiC build pipelines:** <https://sonic-build.azurewebsites.net/ui/sonic/pipelines>
- **SONiC project home:** <https://sonicfoundation.dev/>
- **FRR (routing stack inside SONiC):** <https://docs.frrouting.org/>

---
