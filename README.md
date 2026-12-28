# Akrem Chabchoub

Software engineer and SRE in France.

I build backend and platform tools, and I contribute to open source projects that other people already run: Swarm Bee, Beekeeper, and Kubeflow.

The work I care about is simple to describe. Stop the expensive mistake before it happens. Show evidence when a cluster is failing. Keep the computer useful while you fix the small thing in front of you.

## open source

- [ethersphere/bee](https://github.com/ethersphere/bee): merged work on retrieval errors, tag listing, feed reads, ENS resolution, logging, and flaky tests.
- [ethersphere/beekeeper](https://github.com/ethersphere/beekeeper): merged work on AutoTLS, feed metrics, CI linting, and check retries.
- [kubeflow/notebooks](https://github.com/kubeflow/notebooks): first merged change was [workspace listing JSON](https://github.com/kubeflow/notebooks/pull/134). Later merges include [WorkspaceKind samples](https://github.com/kubeflow/notebooks/pull/906) and a [WSK listvalues API](https://github.com/kubeflow/notebooks/pull/972).

On 26 May 2026 I spoke at Cloud Native Tunis: [Open Source Contributions that Matter](https://ocgroups.dev/cncf/group/cloud-native-tunis/event/thyvcsj). The talk is the path from a first Kubeflow issue to working with maintainers.

## featured work

### kubectl-guard
A shell guard around `kubectl`. If the current cluster looks like production, it stops the command before it can change the wrong place.

[github.com/akrem-chabchoub/kubectl-guard](https://github.com/akrem-chabchoub/kubectl-guard)

### correctly
A typing helper for the moment you forget the keyboard layout. You meant `hello world`, the keys produced Arabic letters, and the tool converts the text back.

[github.com/akrem-chabchoub/correctly](https://github.com/akrem-chabchoub/correctly)

### gossipsub-k8s-lab
A six-peer GossipSub network on Kubernetes. Go and Python peers share one topic. A NetworkPolicy cuts two peers off, Grafana shows the drop, and an alert fires and clears.

[github.com/akrem-chabchoub/gossipsub-k8s-lab](https://github.com/akrem-chabchoub/gossipsub-k8s-lab)

### Span
A Kubernetes operator for address ownership. One cluster claims one prefix. A second overlapping claim is refused. Git, Flux, and a small Rust helper apply that claim to the cluster and the kernel.

[github.com/akrem-chabchoub/Span-Go-K8S-operators-Sylva](https://github.com/akrem-chabchoub/Span-Go-K8S-operators-Sylva)

### BeeScope
A live debugger for a local Bee cluster. It draws nodes, peer links, and only the activity a real source observed. Symptoms stay one click away from the evidence.

[github.com/akrem-chabchoub/bee-watcher](https://github.com/akrem-chabchoub/bee-watcher)

### keyboard blocker
A Mac app that pauses the keyboard while you clean it. The machine can stay on. A download, a call, or music does not need a shutdown. The trackpad still works, and the lock ends on a timer.

[github.com/akrem-chabchoub/keyboard-blocker](https://github.com/akrem-chabchoub/keyboard-blocker)

### portguard
A local helper for the day two apps want the same port. It can free the port, or move the new app to the next free one.

[github.com/akrem-chabchoub/portguard](https://github.com/akrem-chabchoub/portguard)

## how I work

I prefer a small tool with a clear limit over a large claim. If a lock can fail, the README says so. If a lab result was measured, the report keeps the numbers.

Most of this public work is Go, Kubernetes, and local developer tools. The tests live next to the code.

## contact

[linktr.ee/akremchabchoub](https://linktr.ee/akremchabchoub)
