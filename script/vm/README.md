# Running cgroup v1 tests with Lima

The cgroup v1 tests require a Linux host using cgroup v1.
[Lima](https://lima-vm.io/) can be used to run these tests in an
AlmaLinux 8 virtual machine, as used in CI.

With Lima and Go installed on the host, start and provision the VM
from the root of the repository:

```bash
export LIMA_WORKDIR=/
limactl start --plain --name=default --cpus=2 --memory=4 --disk=60 template:almalinux-8
limactl cp -r . default:cgroups
lima bash -c "cd ~/cgroups && sudo script/vm/provision.sh $(go env GOVERSION | sed 's/^go//')"
```

Verify that the VM is using cgroup v1:

```bash
lima stat -fc %T /sys/fs/cgroup
```

The output should be `tmpfs`, not `cgroup2fs`.

Run the tests:

```bash
lima bash -c 'cd ~/cgroups && CGO_ENABLED=1 /usr/local/go/bin/go test -exec sudo -v -race -coverprofile=coverage.txt -covermode=atomic ./...'
```

Stop and remove the VM when no longer needed:

```bash
limactl stop default
limactl delete default
```
