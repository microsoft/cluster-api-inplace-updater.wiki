## Overview

In this setup:
- development happens in Windows;
- testing happens in Ubuntu (Hyper-V);
- files are shared by Hyper-V's Shared Drives.

## Setup

- enable Hyper-V;
- enable Hyper-V [Enhanced Session Mode](https://learn.microsoft.com/windows-server/virtualization/hyper-v/learn-more/Use-local-resources-on-Hyper-V-virtual-machine-with-VMConnect);
- create Ubuntu using Hyper-V [Quick Create](https://learn.microsoft.com/virtualization/hyper-v-on-windows/quick-start/quick-create-virtual-machine);
- [share drives](https://learn.microsoft.com/virtualization/hyper-v-on-windows/user-guide/enhanced-session-mode) to Ubuntu which contains repositories, etc.

Side note: [microsoft/linux-vm-tools](https://github.com/microsoft/linux-vm-tools) (Hyper-V Linux Guest VM Enhancements) has been archived. It is not trivial to integrate Ubuntu with Hyper-V which is [created in the traditional way](https://learn.microsoft.com/windows-server/virtualization/hyper-v/get-started/create-a-virtual-machine-in-hyper-v?tabs=hyper-v-manager) without Quick Create.

## Tips

### Run selected E2E

``` bash
make GINKGO_FOCUS="When upgrading a workload cluster using ClusterClass \\[ClusterClass\\]" capi-test-e2e
```

## Troubleshooting

> Makefile: *** target pattern contains no '%'. Stop.

This is due to the path for a shared drive which contains `:`.

``` bash
mkdir ~/P
bindfs --no-allow-other ~/shared-drives/P: ~/P
```

> ln: failed to create symbolic link: Function not implemented

This is related to `bindfs`. Modify `cluster-api/scripts/go_install.sh` as workaround.

``` bash
# install the golang module specified as the first argument
go install "${1}@${3}"
# mv "${GOBIN}/${2}" "${GOBIN}/${2}-${3}"
# ln -sf "${GOBIN}/${2}-${3}" "${GOBIN}/${2}"
cp "${GOBIN}/${2}" "${GOBIN}/${2}-${3}"
```

> hack/version.sh: Permission denied

This is because the execution permission is not available on `version.sh`.

``` bash
chmod +x cluster-api/hack/version.sh
```

> scripts/go_install.sh: Permission denied

This is because the execution permission is not available on `go_install.sh`.

``` bash
chmod +x cluster-api/scripts/go_install.sh
```

> /usr/bin/env: ‘bash\r’: No such file or directory

This is related to CRLF.

``` bash
git config core.autocrlf false 
git rm --cached -r . 
git reset --hard
```

> Too many open files

This is [related to Docker](https://cluster-api.sigs.k8s.io/user/troubleshooting#cluster-api-with-docker----too-many-open-files).

``` bash
sudo sysctl fs.inotify.max_user_watches=1048576
sudo sysctl fs.inotify.max_user_instances=8192
```

> panic: Your Test Panicked: Expect(os.MkdirAll(filepath.Dir(logMetadataFile), 0750)).To(Succeed())

This is due to the path which is too long.
