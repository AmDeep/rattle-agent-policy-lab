# Rattle Agent Policy Lab

A source-level Rattle example for small agent-control checks:

- remaining action budget never exceeds the configured limit;
- a proposed tool action fits only when its cost is within the remaining
  budget;
- a requested tool identifier matches the allowlisted identifier.

The program is deliberately model-agnostic. It demonstrates a policy boundary
that can sit between any planner and tool executor; it does not call a model or
perform external actions.

## Validation status

This repository is an **uncompiled Rattle source preview**. The code has not
been compiled or proof-checked. Anthropic's Rattle README describes the language
as a research preview, says it is not maintained, and warns against production
use. Its compiler bootstrap is documented to require x86-64 Linux, AVX2, 32 GiB
of RAM, about 10 GB of disk, and roughly four to six hours. Do not treat this
example as a security guarantee.

## Try it with the pinned upstream source

The current Rattle project has no package registry and bootstraps its compiler
from source. On a machine meeting the upstream requirements:

```sh
git clone https://github.com/anthropics/rattle.git ../anthropics-rattle
git -C ../anthropics-rattle checkout "$(cat UPSTREAM_RATTLE_REVISION)"
cd ../anthropics-rattle/rattle
./bootstrap.sh
cd -
bazel build //:policy_demo
bazel run //:policy_demo
```

## Portfolio companions

- [Rust Agent Control Plane](https://github.com/AmDeep/rust-agent-control-plane)
- [Rust Stream Reliability](https://github.com/AmDeep/rust-stream-reliability)
- [Rattle Windowed Stream](https://github.com/AmDeep/rattle-windowed-stream)

This repository's `MODULE.bazel` expects that checkout at
`../anthropics-rattle/rattle`. Build the complete Rattle toolchain before
trying the example. The exact requirements and known limitations are in the
[upstream README](https://github.com/anthropics/rattle/blob/main/README.md) and
[threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md).

## Validation to run

After bootstrapping Rattle, run:

```sh
bazel build //:policy_demo
bazel run //:policy_demo
```

