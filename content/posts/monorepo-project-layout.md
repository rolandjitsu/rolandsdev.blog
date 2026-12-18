---
title: "A project layout for polyglot monorepos"
description: "I used golang-standards/project-layout for years, then kept ending up asking the same thing: where do the other languages go? Here's the polyglot layout I keep converging on."
date: 2026-12-17T10:00:00+09:00
lastmod: 2026-12-17T10:00:00+09:00
draft: false
authors: ["rolandjitsu"]

tags: ["monorepo", "architecture", "polyglot"]
categories: ["Architecture"]
series: []

toc:
  enable: true
---

For years, every Go repo I started began the same way: copy the shape of [golang-standards/project-layout](https://github.com/golang-standards/project-layout). `cmd/`, `internal/`, `pkg/` - you know the drill. It's a great map, and I still use it.

Then my repos stopped being just Go.

## Where does everything go?

A second language always shows up. [Rust](https://www.rust-lang.org/) for a service that needs tight, bounded memory. A [Vite](https://vite.dev/)/React UI. Some C++ I have to link against. Python for glue, a CLI, or a bit of ML. And every single time, I'd waste time rethinking the same silly question: *where does this go?*

golang-standards/project-layout doesn't answer that, and it shouldn't - it's a Go layout. So I'd improvise. `rust/`, or `services/rust/`? Do I nest `rust/crates/`? Where do the `.proto` files live, and where does the generated code go? Where do the Dockerfiles and the k8s manifests sit when five languages share them? I'd make a call, half-regret it a few months later, and reinvent a slightly different version on the next repo.

At some point I noticed I was landing on roughly the same structure every time. So I wrote it down as a template: [monorepo-project-layout](https://github.com/rolandjitsu/monorepo-project-layout).

## One rule: native tooling, no Bazel (not yet)

I did try the heavy build engines. [Bazel](https://bazel.build/) can absolutely do this, and at a big enough scale it's the way to go. But for the repos I actually work in, the friction is too much: you stop writing Rust and start writing build rules, and every tool your ecosystem gives you for free now needs a wrapper. (I do plan to try both on `exp/bazel` and `exp/moon` branches, to see how they fit.)

So the layout has one rule: *each language gets its own flat workspace at the root, and the only thing shared between them lives at the boundary - not in the code.* `cargo`, `go`, `bun`, `cmake`, and `uv` all work exactly as their ecosystems expect, with nothing foreign in between.

## What I converge on

```text
monorepo-project-layout/
├── proto/      # the contracts - one source of truth
├── api/        # generated stubs (Go, Rust, C++, Python), checked in
├── crates/     # Rust workspace (single root Cargo.toml)
├── go/         # Go workspace (cmd/, internal/, pkg/)
├── ui/         # Bun + Vite + React
├── cpp/        # CMake + Ninja + vcpkg
├── python/     # uv workspace
├── deploy/     # Dockerfiles, k8s, Helm, Argo, infra
└── scripts/, adr/, docs/, runbooks/
```

A few decisions, learned from doing this the wrong way a few times:

- **Languages are flat and native.** `crates/`, not `rust/crates/` - that empty `rust/` wrapper buys you nothing and splits your lockfile. Each workspace is the real thing: a single root `Cargo.toml`, a `go.work`, Bun workspaces, a `uv` workspace. Open any one of them and your editor just works.
- **Contracts at the boundary, not shared code.** Services communicate over [Protobuf](https://protobuf.dev/) in `proto/`, linted by [Buf](https://buf.build/). That's the integration point - not a shared utility crate that quietly couples a Go service to a Rust one. The UI stays out of gRPC entirely and communicates with a small gateway over HTTP and SSE.
- **Generated code is checked in, under `api/`.** A fresh clone compiles and autocompletes with no codegen step, and CI fails if `api/` drifts from `proto/`. I went back and forth on this one, but checked-in stubs have saved me far more pain than they've caused.
- **One place for the ops stuff.** `deploy/` holds the Dockerfiles, Kustomize, Helm, and infra that every service shares, instead of scattering a `Dockerfile` into each language's corner.

## It's not just the layout

The layout is most of the value, but a few small tools make some tasks easier by automating the repetitive bits:

- **One scaffold CLI.** `just new crate my_worker`, `just new go-svc my-gateway`, `just new proto orders v1`. New components land in the right place with their manifests and CI already wired - so the layout doesn't drift as soon as I'm too lazy to follow it.
- **CI that only builds what changed.** [dorny/paths-filter](https://github.com/dorny/paths-filter) gates each language's jobs, and [Supercargo](https://github.com/rolandjitsu/supercargo) - a little tool I built - walks the dependency graph to build only the Docker images whose inputs actually changed, instead of rebuilding everything or trusting a hand-written path glob.
- **One CI comment, every language.** [barnacle](https://github.com/rusty-crab-labs/barnacle) collapses tests, coverage, and timings from all five workspaces into a single sticky pull request comment, so I'm not clicking through five job logs to see what broke.

## What it isn't

It's opinionated, and it's a starting point - not a framework. The echo service, the gRPC-across-four-languages demo, and the PyO3/nanobind FFI bits are there to prove the wiring; delete the ones you don't need. Most repos won't use all five languages, and that's fine - the shape holds whether you keep two or all of them.

## Take what's useful

This is just what I use, written down so I stop reinventing it. If it saves you one argument about where the Rust/Go/Python goes, it did its job. 🙂

Have a look, steal the parts that fit, and if you'd lay something out differently I'd genuinely like to hear it: [github.com/rolandjitsu/monorepo-project-layout](https://github.com/rolandjitsu/monorepo-project-layout).
