# Kubernetes Installation Tutorial

Oke, gw bikin beginian karena ada banyak tutorial di luar sana untuk install Kube, tp somehow stepnya beda2 sampai gw sendiri bingung kyk "njirlah ini gw mesti ngikutin tutorial yg mana?", sampai akhirnya kemarin (27 Agustus 2026) gw nemu tutorial di Youtube yg ini: https://www.youtube.com/watch?v=wIZamzt7MkM&t=216s, gw ikutin langkahnya (+ bantuan Claude tentunya) dan akhirnya berhasil gw deploy cluster 3 VM Ubuntu, dengan 1 sebagai Control Plane, dan 2 sebagai Worker. Dokumentasi ini gw buat supaya ada patokan guide buat diri sendiri (bisa juga buat orang lain) kalo mau install Kube di **Ubuntu**, karena ini step by step nya banyak dan kalo ga dicatet mah pasti lupa.

## Specifications
Buat guide di sini, gw rincikan spek VM serta OS nya:
|No|OS |Memory |Disk |Role |
|-----|-----|-----|------|-----|
|1 |Ubuntu Server 26.04 |4GB |25GB |Control Plane |
|2 |Ubuntu Server 26.04 |4GB |25GB |Worker |
|3 |Ubuntu Server 26.04 |4GB |25GB |Worker |

## Tools

Ini tools/software yg gw pake, yg dicontohin orang lain bisa beda atau sama, tp setidaknya tools inilah yg bisa work di gw:
- containerd.io (pake docker.io jg bisa btw)
- kubeadm
- kubectl
- kubelet
- calico (sebagai CNI)

## Installation

1. Install dulu 3 VMnya di Hypervisor, terus nyalain juga **SSH Servernya**, ga perlu gw tulis lah ya guide begituan di sini.
2. Dari titik ini, step by step yg dilakukan itu untuk **Control Plane** dan **Worker**, jadi kerjain secara paralel. Untuk step awal, update dulu packagenya
	```
	sudo apt update
	sudo apt upgrade
	```
3. Matiin Swap Memory untuk VMnya
	```
	sudo swapoff -a
	```
4. Diswapoff doang ga cukup, lu harus matiin tu swap secara permanen di config filenya
	```
	sudo nano /etc/fstab
	```
	Di situ, kasih comment di baris yg ada kyk `/swap` nya, abis itu save
5. Enable IPv4 packet forwarding
	```
	cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
	net.ipv4.ip_forward = 1
	EOF
	
	sudo sysctl --system
	```
6. Pastiin kalo `net.ipv4.ip_forward` valuenya udh 1 pake:		
	```
	sysctl net.ipv4.ip_forward
	```
7. Install dan setup containerd:
	```
	sudo apt update
	sudo apt install ca-certificates curl
	sudo install -m 0755 -d /etc/apt/keyrings
	sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
	sudo chmod a+r /etc/apt/keyrings/docker.asc


	sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
	Types: deb
	URIs: https://download.docker.com/linux/ubuntu
	Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
	Components: stable
	Architectures: $(dpkg --print-architecture)
	Signed-By: /etc/apt/keyrings/docker.asc
	EOF


	sudo apt update
	```
8. Install package containerd nya
	```
	sudo apt install containerd.io
	```
9. **Start** dan **Enable** containerdnya
	```
	sudo systemctl start containerd
	sudo systemctl enable containerd
	```
10. Kube perlu pake yg namanya **cgroup**,  intinya ini tuh fitur kernel Linux yang fungsinya ngatur dan ngebatasi resource (CPU, Memory, I/O, Disk, dll). Jadi dialah yg ngeisolasi resource antar pod, maupun pod dengan proses sistem lain, buat ngaturnya pake command ini:
	```
	containerd config default | sed 's/SystemdCgroup = false/SystemdCgroup = true/' | sed 's/sandbox_image = "registry.k8s.io\/pause:3.6"/sandbox_image = "registry.k8s.io\/pause:3.9"/' | sudo tee /etc/containerd/config.toml
	```
