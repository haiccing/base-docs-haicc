# boot

Boot at build time and at runtime: the senses of the word, the implementation route and the change sequence.

Boot has two sides: at build time, an implementation route; at
runtime, a change sequence of running code that evolves to the proper
platform runtime setup. This page
owns only the order, the relations, each part's status, the senses of
the word, why each is so now and how it may evolve; every other
fact is its package's.

## Senses of boot

- **The boot program**, also "the boot" and "the cold boot":
  `base-component-boot`'s `run.js`, which puts the boot mrepo in place
  and starts its runtime; run by `haicc boot/deploy`, the machine
  level, not the boot protocol (`base-component-boot`, "Steps";
  `base-app-haicc`).
- **The minimal boot**: `base-boot-boot`, a program that deploys a
  package given as a named OS, `boot/<name>`, the package unpacking
  itself there through its `/deploy` entry (its `deploy.js`), then
  links to it from its own folder, `boot/boot`; nothing of the platform
  in its program. Beside the runtime sequence, not yet in it: the app's
  `haicc boot/deploy` runs `base-component-boot`. The first package it
  deploys, `base-runtime-minimal`, unpacks itself and starts its runtime
  last (Runtime, "The minimal boot's path").
- **The boot mrepo**: `local/boot`, the root of an install, put in place
  by the boot program, not service managed (`base-component-boot`, "The
  boot mrepo"; `base-docs-haicc`, "Levels").
- **The `boot` protocol**: deploy, teardown and redeploy of the mrepos
  linked in an mrepo, `haicc . boot/deploy <position> <package>`
  (`base-package-boot`; `mrepo-base-boot`).
- **An mrepo's `boot` hook**: its hooks record's `boot` (laid from its
  defining package's `mrepo/runtime/hooks/boot.haicc`), run by its
  runtime at every start, before anything is taken in
  (`base-docs-package`, `howto/hooks`; `base-docs-haicc`, "Terms",
  hook). The runtime's `booted({ repo })` waits for it
  (`mrepo-base-runtime`).
- **The service state `booted`**: where a service-managed mrepo starts,
  before `initialise` (`base-package-service`).
- **The program's "Booted:" line**: its outcome, the boot mrepo's boot
  hook done (`base-component-boot`, "Steps").
- **Booted, in full**: every fixture's operational test passed; not
  built (Runtime, step 8).
- **The warm boot**: `base-package-warm-boot`, the `warm-boot` protocol
  in the boot mrepo: the install's mrepos read from their folders, a
  protocol of the boot mrepo's runtime, needing no registry (Build
  time, 1).
- **Cold initial and cold deployed**: the two modes of a boot, an
  install's first from the sources, or one an installing manager
  triggers; today's boot is the initial in effect, the deployed not
  built (`base-docs-vision`, "Solutions", two modes).
- **A how-to's boot**: `base-package-howto`, deployed, an mrepo a
  how-to runs in, `<key>/boot`; parked.

## Build time

The implementation route: the stages the platform is built in, each on
the one before. What is
expected is how it will probably go, not a commitment, and may or may
not yet be on the roadmap or the vision; where it is
agreed, the page pointed to says so.

1. **The boot's code generations**: successive implementations, the
   runtime's included, each executing independently, from simple to
   fully featured, not the code operational on the platform once it
   is deployed fully and running; each generation is simple, with just enough to start the
   next, and carries its own copy of the code it uses, its own version,
   not necessarily the one the platform runs. Built: the boot program,
   on its own copies, makes no request and follows none; it puts the
   boot mrepo in place and starts its runtime (`base-component-boot`,
   "Design"). The boot mrepo's runtime takes over: it deploys the
   schema registry, a fixture, and activates the warm boot (a protocol
   reading the install's mrepos from their folders, needing no
   registry: the mrepo registry's folder form, which its component is
   expected to start from); from there, the platform's runtime, every mrepo its own instance, typed from its
   first record. Why now: a repository has
   to be in place before anything can run a request or resolve a type.
   Expected: the warm boot the folder mode
   under the mrepo registry (`base-docs-vision`, "Solutions", folder
   first); a check of the sources before the boot (`base-docs-hdlc`,
   "Principles", air-gapped).
2. **The working set, a package at a time**: the packages brought to
   the request's structure and to schemas, in place, names kept.
   In part: the boot mrepo's packages, the schema registry's,
   `service`, `crud`, the docs mrepo's component and the `haicc` app;
   the rest parked at their last
   release. Why now: a package is deployed on its own, so the test
   surface stays what changed, and migrated code
   never calls a package not yet migrated (`base-docs-hdlc`, "Schema
   migration"). Expected: the parked packages brought over one by
   one, each end-to-end script back as its packages are, then the
   full test (`base-docs-hdlc`, "Schema migration").
3. **The data in motion layer**: the request layers, records around a
   request in topics, the platform implementation's bootstrapping;
   `base` runs on data change records (`base-docs-avro`, "`base` runs on
   data change records"; `base-docs-vision`, "Mycelium").
   - **The variants**: built, the request topics' and the runtime
     layer's, a variant naming what is at its position (`base-docs-avro`,
     "Data shapes"; `base-docs-package`, `mrepo/avro`).
   - **The record naming its value's type**: built, `headers.valueType`
     (`base-docs-avro`, "Data shapes").
   - **The bootstrapping structures fixed in code**: checked at build
     time by compatibility; nothing preloaded. Built (`base-docs-avro`,
     "Build time and runtime apart").
   - **Records first**: built for the `runtime` layer (its identity and
     service state topics, its hooks typed by their folder's variant);
     `main`'s data and the other layers' files are documents
     (`base-docs-vision`, "Mycelium").

   Why now: no type can be held before the schema registry answers, so
   what is needed before it is fixed in code and checked at build time;
   and `base` reads data from its change records, not from data built
   from them. Expected: the working set's data brought to records in
   the envelope, each naming its type (`base-docs-avro`, "What is
   next"); an attachment's content plain JSON by default, its type its
   contract; the local execution plane's message logs
   (`base-docs-hdlc`, "Single concern", an exception path).
4. **A later family from the data**: a family after `base`, working
   from the data directly once mycelium builds data from its change
   records; the platform's system data in that higher layer. Not built
   (`base-docs-vision`, "Mycelium"). Why not now: mycelium does not
   build it yet. Expected: the data in motion layer stays the
   implementation's boot below it.
5. **The install, for now**: Linux first, `sh` scripts before Bare
   (`base-linux-haicc`); the sources folders on the machine
   (`base-docs-haicc`, "Terms", sources); every mrepo on the
   `filesystem` storage (`base-docs-package`, `mrepo`, "Modes and
   storage"). Why now: only what is a showstopper is done now; the
   mrepo setup is covered fully once the workbench has an MVP.
   Expected: `main` on a Corestore, the other
   layers on disk (`base-docs-vision`, "Storage").

## Runtime

The change sequence, what runs, a step at a time, from the machine to
a solution's install, each step on what the one before brought up.

1. **Before the boot program**: `haicc-install.sh` and the `haicc` sh
   scripts on the machine; the sources linked or downloaded, Bare put
   in place (`haicc prereq`); then `haicc boot/deploy`, the app on
   Bare, runs the boot component's bundle from the sources. Relies on:
   `sh`, then Bare. Hands on: Bare, the sources, the work folder.
   Built (`base-linux-haicc`; `base-app-haicc`).
2. **The boot program**: on Bare, the boot mrepo built from its list in
   the store, its packages placed, its runtime started. Relies on: Bare,
   the sources folders, its own copies, no schema. Hands on: a
   repository at `<work>/mrepos/boot/` and its runtime's process. Built
   (`base-component-boot`, "Steps").
3. **The boot mrepo's runtime**: the runtime package's bundle from the
   boot mrepo's own `packages/`, a process of its own. Relies on: its
   repository and its packages, the structures fixed in code; its
   `avro` layer holds no types. Hands on: a runtime, its local
   connection. Built (`base-package-runtime`).
4. **Every mrepo's own start**: the protocol protocol opened by the
   runtime itself; the `boot` hook's lines, its own requests; the inbox
   opened once they are done; the `commission`, at every start; the
   service from `booted` where it has one. Relies on: its packages'
   hooks. Hands on: an mrepo taking commands. Built
   (`mrepo-base-runtime`; `base-docs-haicc`, "Terms", hook, lifecycle).
5. **The schema registry**: the boot mrepo's boot hook's first line
   deploys it, `local/avro-registry`, a fixture; its own start (step 4),
   its commission loading every type of the sources. Relies on: the
   boot protocol, the sources its packages manifest records. Hands on:
   every core type, reached by each mrepo's link in its `avro` layer.
   The boot hook then activates the boot mrepo's protocols and extracts
   its info; the program prints "Booted:". Built
   (`base-component-avro-registry`; `base-component-boot`, `mrepo`).
6. **The mrepo registry**: in part: the work folder's `mrepos/`, made by
   the boot program, kept by deploy and teardown, read by
   `haicc/mrepos` and `warm-boot/mrepos`; the component on it not built
   (`base-docs-vision`, "Solutions", folder first).
7. **The docs**: in part: `base-component-docs` deployed by a command,
   not by the boot, not yet a fixture (`base-component-boot`,
   `howto/docs`; `base-docs-haicc`, "Levels"). Built: the usual
   packages and its own, the runtime ring and the component; what it documents, what the sources offer
   (`base-component-docs`, "Decided"); the fixture a step of its own.
8. **Booted, in full**: not built: every fixture's operational test
   passed (`base-docs-vision`, "Solutions"). Today "Booted:" is step 5
   done.
9. **A solution's install**: in part: the workbench, one deploy at the
   root, its commission deploying its components (`base-docs-haicc`,
   "Levels"), parked; `base-solution-boot`, the fixtures wrapped, not
   built (`base-docs-vision`, "Solutions").

- **The minimal boot's path**, beside the sequence: `base-boot-boot` on
  Bare, run and ended, places a package at `boot/<name>` and invokes its
  `/deploy`; the package unpacks itself (`base-package-unpack`): the
  runtime plane, its list placed, its layers, the folders committed;
  then its runtime started last, `base-runtime-minimal`, detached, ready
  once its `runtime/start` record is committed; no boot hook, no
  commission. Every step a record in the runtime plane's done. Deployed
  again: its runtime running, nothing done; not running (the machine
  restarted), every step again and its runtime started. Relies
  on: Bare, `<work>/sources/`. Hands on: a deployment and its runtime,
  taking no requests yet. Built (`base-boot-boot`;
  `base-runtime-minimal`).
- **Booting again**: the boot program run again keeps what is built and
  a runtime running (`base-component-boot`, `mrepo`). A fixture whose
  runtime is not running, after the machine restarts, is not started
  again: the workbench solution's, not yet in scope.
- **Teardown**: `base-app-haicc`; `base-package-boot`. No upgrade in
  place (`base-docs-hdlc`, "Products").
- **Failure**: a boot hook line that fails stops the runtime and the
  boot with it (`mrepo-base-runtime`; `base-component-boot`, "Steps");
  a runtime that ends otherwise: `base-docs-hdlc`, `known-issues`. A
  registry that stops answering later: its repair by a rebuild not
  built (`base-docs-vision`, "Solutions").
- **A pair's boot**: a deploy into a container, the container's own
  haicc install booted in it; parked: its flag, `container`, and the
  boot protocol's path to it come back with the container package
  (`mrepo-base-boot`, `pair`).
- **The boot hook's limits**: `base-docs-hdlc`, `known-issues`.

## Keeping it

A step that changes a stage, a step of the sequence or a sense of the
word says so in its plan and brings its line here up to date: what it
is, its status, its pointer.
