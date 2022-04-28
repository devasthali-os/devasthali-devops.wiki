
```bash
$ limactl start podman-lima.yaml
? Creating an instance "podman-lima" Proceed with the current configuration
INFO[0001] Attempting to download the image from "https://cloud-images.ubuntu.com/focal/current/focal-server-cloudimg-amd64.img"  digest=

$ limactl list
NAME           STATUS     SSH                ARCH      CPUS    MEMORY    DISK      DIR
podman-lima    Stopped    127.0.0.1:60906    x86_64    4       4GiB      100GiB    /Users/prayag/.lima/podman-lima


$ limactl delete podman-lima
INFO[0000] The QEMU process seems already stopped       
INFO[0000] The host agent process seems already stopped 
INFO[0000] Removing *.pid *.sock under "/Users/prayag/.lima/podman-lima" 
INFO[0000] Removing "/Users/prayag/.lima/lima-podman/ga.sock" 
INFO[0000] Removing "/Users/prayag/.lima/lima-podman/ha.sock" 
INFO[0000] Deleted "podman-lima" ("/Users/prayag/.lima/podman-lima") 
```

