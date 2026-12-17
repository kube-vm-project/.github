<p align="center">
  <img src="https://raw.githubusercontent.com/kube-vm-project/docs/main/assets/icon/social-preview.png" alt="kube-vm" width="640">
</p>

# kube-vm

kube-vm is a lightweight KVM virtual machine runner for Linux, written in Go. It boots Linux kernels directly for fast start-up, and can be driven from a local runner, a daemon, the `kube-vmctl` CLI or an optional browser UI.

## Highlights

- **Fast, direct boot** with full control over kernel, CPU, memory and boot arguments.
- **Complete VM lifecycle**: pause, checkpoint, restore and cold-boot, with memory encryption at rest.
- **Virtio devices** for console, block storage, networking and vsock.
- **Flexible storage** with copy-on-write and growable disks, plus offline disk forensics.
- **Image builds** that turn Docker images into bootable root disks.
- **Agentic VMs** for running AI coding agents in isolated, audited sandboxes.

## Get involved

- 📖 Read the [documentation](https://kube-vm-project.github.io/docs/))
- 💻 Explore the [kube-vm source](https://github.com/kube-vm-project/kube-vm) - to be made public soon!
- 🐛 Raise issues and contribute pull requests — contributions are always welcome!
