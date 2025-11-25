## Platform: 
  - qemu over x86
  - macbook pro M3
  - limit: 16GB RAM, 8 CPUs
 
## Installation of qemu and lima
```
brew install lima
brew install qemu

limactl stop ubuntu-2204 2>/dev/null || true
limactl delete ubuntu-2204 2>/dev/null || true

limactl create --name=ubuntu-2204 https://raw.githubusercontent.com/thewisenerd/lima-templates/master/22.04.yaml

limactl start ubuntu-2204
limactl stop ubuntu-2204 2>/dev/null || true

limactl list

limactl shell ubuntu-2204
```

## Configuration of VM via `limactl edit ubuntu-2204`
```
# Please edit the following configuration for Lima instance "mako"
# and an empty file will abort the edit.

minimumLimaVersion: 1.1.0
images:
# Try to use release-yyyyMMdd image if available. Note that release-yyyyMMdd will be removed after several months.

- location: "https://cloud-images.ubuntu.com/releases/jammy/release-20250702/ubuntu-22.04-server-cloudimg-amd64.img"
  arch: "x86_64"
  digest: "sha256:80232fb756d0ba69d3ff4b0f717362d7cb24f55a5f1b4f63e9e09c7f6bed99d2"
- location: "https://cloud-images.ubuntu.com/releases/jammy/release-20250702/ubuntu-22.04-server-cloudimg-arm64.img"
  arch: "aarch64"
  digest: "sha256:7b86a56f8069b7f7ea20dcaa9a9711a03db0bd37118c632474474338792613b6"
- location: "https://cloud-images.ubuntu.com/releases/jammy/release-20250702/ubuntu-22.04-server-cloudimg-riscv64.img"
  arch: "riscv64"
  digest: "sha256:abcb32e3b22ba819e13e06af193214b99112a3308595c1715196f9bd86777ce6"
- location: "https://cloud-images.ubuntu.com/releases/jammy/release-20250702/ubuntu-22.04-server-cloudimg-armhf.img"
  arch: "armv7l"
  digest: "sha256:80328e8f238b6a7efb2a07cae8e585728820968ed5ae4f654c53eef2942ba0db"
- location: "https://cloud-images.ubuntu.com/releases/jammy/release-20250702/ubuntu-22.04-server-cloudimg-s390x.img"
  arch: "s390x"
  digest: "sha256:7c71c8e51ca17f67014326873ac2f0bf3b9908d1be75067957e60a4862464dd6"
- location: "https://cloud-images.ubuntu.com/releases/jammy/release-20250702/ubuntu-22.04-server-cloudimg-ppc64el.img"
  arch: "ppc64le"
  digest: "sha256:a1037c2fb24c6211b48b084e824f7ba927ff84820ef81b15d00f8db267e9c801"
# Fallback to the latest release image.
# Hint: run `limactl prune` to invalidate the cache

- location: https://cloud-images.ubuntu.com/releases/jammy/release/ubuntu-22.04-server-cloudimg-amd64.img
  arch: x86_64

- location: https://cloud-images.ubuntu.com/releases/jammy/release/ubuntu-22.04-server-cloudimg-arm64.img
  arch: aarch64

- location: https://cloud-images.ubuntu.com/releases/jammy/release/ubuntu-22.04-server-cloudimg-riscv64.img
  arch: riscv64

- location: https://cloud-images.ubuntu.com/releases/jammy/release/ubuntu-22.04-server-cloudimg-armhf.img
  arch: armv7l

- location: https://cloud-images.ubuntu.com/releases/jammy/release/ubuntu-22.04-server-cloudimg-s390x.img
  arch: s390x

- location: https://cloud-images.ubuntu.com/releases/jammy/release/ubuntu-22.04-server-cloudimg-ppc64el.img
  arch: ppc64le

mounts:
- location: "~"

- location: "{{.GlobalTempDir}}/lima"
  mountPoint: /tmp/lima
  writable: true
arch: x86_64
vmType: qemu
plain: true
cpus: 8
memory: 16GiB
```

## install Mako
```
export DEBIAN_FRONTEND=noninteractive
echo '* libraries/restart-without-asking boolean true' | sudo debconf-set-selections
echo 'NEEDRESTART_MODE=a' | sudo tee /etc/needrestart/conf.d/disable.conf

git clone --recursive https://github.com/makodb/mako.git

bash apt_packages.sh
bash install_rustc.sh
bash src/mako/update_config.sh

make -j8
```

### One key observation
All 8 cpu cores can be used; but compilation is very slow, looks like they bottleneck by one thread. If check the Macbook itself `ps aux | grep qemu-system top -o cpu`, the cpu is used around 700-800%, which suggests qemu really uses 8 cpu cores. The simulation is really slow.
