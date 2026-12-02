# base-docs-haicc

The haicc platform: what it is, its levels from the machine to the swarm, and our terms.

haicc runs software as mrepos: repositories that run, their data in
layers and a runtime executing the requests posted to them. On a
machine, one command reaches an install of mrepos, local ones and
swarms of peers; each answers about itself. Packages make the mrepos,
protocols are what they offer, and the documentation is read from the
docs mrepo: `haicc docs info/get <keywords>`.

## Links

- [boot](boot/)
- [test](test/)
- [test-reports](test-reports/)
- [modules](modules/)

## Levels

- **The machine**: on Linux, the `haicc` command: a folder linked or the
  packages downloaded from their releases, Bare put in place, the
  sources. Every command starts here.
- **The boot mrepo**, `local/boot`: the root of an install, the first
  mrepo, put in place by the boot, which sorts the work folder first
  (`mrepos/`, the install's registry; `scripts/`). It deploys the others
  and takes commands at `.`: `haicc . <protocol>/<action>`.
  No service: nothing upstream manages it; the schema registry has none
  either.
- **The docs mrepo**, `local/docs`, a fixed name in the base family: one
  an install, always `docs`, so what reads it (the help viewer) finds it
  by its unique URI wherever it is deployed. Deployed in the boot mrepo (or by
  the workbench, at `workbench/docs`), the install's documentation:
  every package in its store, built at its `initialise`, split on
  package, read with `info` in a package's context.
- **The host**, `local/host`: the mrepo a machine is managed with,
  service managed; applications, swarms and their peers are deployed in
  it. `haicc host <protocol>/<action>`. On an install with the
  workbench, the workbench fulfils this role (below): the role counts,
  not the mrepo's name.
- **A swarm and its peers**: a swarm is made by the host
  (`swarm/create swarms/<swarm>`): a node in its `main` whose kind is
  `swarm`, with its master, the swarm's first peer, and its lookup db.
  Peers are deployed into it (`swarm/deploy swarms/<swarm>/<name>`),
  each an mrepo, `<swarm>/<name>`, registered by the host that created
  it. Every peer runs `rns` on the swarm's lookup db: `rns/status` says
  who is registered and active. A peer's log is its request log, as every mrepo's: read where it is
  (`crud/read "done/*" --flags layer=request`). A peer
  reaches another by its unique URI, `haicc <swarm>/<name>
  <protocol>/<action>`: dispatched, resolved by `rns`, delivered to it
  directly. A peer can have a replica in a
  container, linked as `container`; or it runs in a container on its
  own haicc install, a pair (its flag, `container`, comes back with the
  container package).
- **The workbench**, `local/workbench`: a solution, the development and
  testing environment, the local manager in the host's role. One
  command on a fresh install, `haicc . boot/deploy workbench
  haiccing/base-solution-workbench`, deploys it; its commission deploys
  its components below it, the docs mrepo and SPLectral
  (`workbench/docs`, `workbench/splectral`), each commissioned by its
  own, then brings it into service. Its `main` holds the `howtos`
  namespace, where how-tos are installed by their key.
- **SPLectral**, `local/splectral`: an app platform beside the host. It
  deploys its components with the boot protocol, installs their
  SPLectral side (`splectral/install`) and serves them in a browser as
  a site, a tab each, a component's section in its content area; its server is the data layer, running the commands a
  component asks for as a terminal does. Its components are packages of
  the `splectral` organisation: the help viewer, the first, and the log
  viewer, a swarm's logs as its master holds them.

## Platforms

haicc is the base; on it, three platforms, one for each type of
component: `myctral` (data), `myctrans` (transformation) and `splectral`
(interaction). Each is an app platform with its packages in an
organisation of its own, beside haicc's own, `haiccing`.

- **The platform itself is haiccing's**: the mrepo that deploys its
  components and its server (`base-package-splectral`); its components'
  packages are its organisation's, and name no other organisation's.
- **An organisation is built, released and sourced by itself**: its
  packages in the sources under `<org>/`, its manifest
  `<org>/manifest.json`. An install sources `haiccing` and the
  organisation of each platform it deploys.
- **A package is named fully qualified**, `<org>/<package>`, always:
  in a command, a list, a manifest. No organisation is assumed, so
  packages of other organisations, a user's later, are named the same
  way.
- **References**: a list (a top-level inclusion) names its own
  organisation's packages only; a package may depend on the
  organisations its own declares (haiccing's for the three platforms),
  written in the organisation's manifest (`depends`).
- **A platform declares its organisation**: its package's
  `package.json`, `"platform": "<org>"`; a list of that organisation is
  its component.
- **Sourcing, an organisation at a time**: `haicc sources download
  <org>`, its manifest an asset of the latest release of its
  documentation package (`<org>/base-docs-<platform>`, haiccing's
  `base-docs-haicc`).
- **One package template, an input source each**: a platform's packages
  are brought to a template very similar to haiccing's
  (`base-docs-package`); what differs is the input source, the
  platform's own organisation.
- **Built so far**: `splectral`, its proof of concept; `myctral` and
  `myctrans` have their organisations, no packages yet.

## Terms

- **package ring** (the human, 2026-11-30: "runtime ring (for runtime),
  package ring in general"; "what the dependency list means is that it
  needs those packages"; "that is the criterium: does the package being
  in the list contribute something to the install that is needed - code
  module dependencies are treated separately, this is about setup"): a
  package and the packages in its list (`mrepo/packages/.layer.json`),
  what is deployed and active when it defines an mrepo; not transitive.
  A package is in a list when it contributes something to the install
  that is needed (a protocol, a layer, a hook, a laid record); code
  dependencies are the modules a package carries, not the list. The
  **runtime ring**: the runtime package's (info, protocol, service,
  the runtime), deployed by boot from outside it.
- **Node and peer** (the human, 2026-11-28: "change to peers"): a
  node is a position in an mrepo's tree, a folder (kept by `.keep`
  where nothing else is there), its kind structure in the `avro` layer
  (a variant, where it has one), its data its document (today: until
  its data is records), its values the leaves (XPath's word); a swarm's member is a
  peer, an mrepo of its own; the word for it everywhere, the code and
  the package names too ("have an agent replace it across the board,
  parked included"). A swarm's members are of two kinds for the
  moment, peer and master (the human, 2026-11-28: "peer and master as
  the two swarm member type names for the moment"); an example child
  mrepo is named the same way, `peer-1`.
- **Names, two forms** (the human, 2026-11-27: "Natural language
  versions: HAICC, SPLectral, SPLectrum. System URI versions all
  lowercase (commands included)"): in prose HAICC, SPLectral,
  SPLectrum; as a URI, a command, a package or organisation name,
  lowercase (`haicc`, `splectral`, `haicc . boot/deploy`).

- **mrepo**: a repository that runs; its data in layers, git branches;
  a runtime executing the requests posted to its inbox.
- **layer**: one branch of an mrepo, with a mode: `main` its data,
  `runtime`, `packages`, `protocols`, `links`, `info`,
  the `haicc` plane's inbox and outbox (`haicc/inbox`, `haicc/outbox`),
  the request layers; `avro`, its register of the types it uses, a
  cache.
- **request**: a form, `{ protocol, action, uri, args }`, or a command
  as typed; executed, recorded, answered through the outbox.
- **protocol**: what an mrepo offers, a set of actions; one package,
  one protocol; offered once it is active.
- **package**: the unit of delivery, a bundle run with Bare; it carries
  its own copies of what it needs.
- **component**: a package that is a list of packages deployed together,
  standalone, as an mrepo of its own; a protocol of its own allowed.
- **solution**: a package that is the mrepos an install is made of: its
  own mrepo's list, and its commission deploying its components below
  it; named by the segment it is deployed at (`workbench`). Not a kind
  the boot knows: what it does is its hooks'.
- **module**: code, carried by packages; a documented method is a
  folder, `external/` for a protocol's actions, `internal/` for code.
- **family**: packages that follow one package specification: `base`.
- **organisation**: the packages of one platform, or haicc's own
  (`haiccing`), built, released and sourced together: a GitHub
  organisation, a folder in the sources, a manifest.
- **position**: where a command stands; a URI names it.
- **unique URI**: an mrepo's name across the install, a path: its
  namespace, then its name (`local/host`, `swarm-1/peer-1`,
  `haiccing/base-package-crud/howto/query/boot`); its folder
  `<work>/mrepos/<unique URI>/`, the install's registry. Never a prefix of another's: no mrepo's
  folder inside another's. Unique with respect to its install: what is
  in `local`, and a how-to's mrepos, only within it; a swarm's peer
  (`<swarm>/<name>`) independent of the install it runs on. Beyond the
  install, in an external context, a domain segment in front makes it
  unique there (not built).
- **namespace**: where unique URIs are made: `local`, what the boot
  mrepo deploys; a node whose kind is a namespace's, the nearest above
  a position: `swarm` (its name the namespace's), `howtos` (the path
  below it the URI: a how-to's key, `<org>/<package>/howto/<name>`).
- **kind**: what a node is, the type of its structure: the variant at
  its position in the `avro` layer (built 2026-12-02, `main`'s; before,
  a document's `{"kind":"swarm"}`, which parked code still writes).
  What a position means, its structure says, not a path (the human,
  2026-12-02: "yes, structure in avro; But not all nodes may need
  structure information"): a kind is structure, the variant at the node's
  position in the `avro` layer naming its type; a node without a kind
  has none. The two kinds that make a namespace, by their types' URIs
  (the human, 2026-12-02: "the URIs are ok, go ahead with them"): `haiccing/base-package-swarm/swarm`,
  `haiccing/base-package-howto/howtos` (each declared when its package
  is brought over).
- **sources**: the folders an install deploys from, in order: what the
  platform, air-gapped, is given access to (the human, 2026-11-28: "the sources
  folder becomes 'what is available to the platform to use', otherwise
  there would be no visibility on the potential capabilities of the
  platform"). Nothing is installed from the internet directly; a
  download only fills a sources folder. Two kinds at the machine level
  (the human, 2026-11-28: "separate the two kinds: external sources for
  the 'boundary processes' and internal sources for the install"): the
  internal sources, the folders the install reads (`sources.list`,
  `folder:<path>`); the external sources, the boundary's
  (`external.list`, `github:<org>`), never read inside: as built, a
  record of where each download came from; nothing reads it to act on
  it yet (the download's safeguards will).
  The install's fixtures are built from the sources, not from what is
  deployed at a moment: the schema registry holds every type their
  packages declare, the docs mrepo documents every package in them
  ("Same applies to docs"). Inside, the sources are the folders each
  mrepo's packages manifest records (the boot writes them, every deploy
  passes them on). Built: the registry reads them; not yet: the docs
  mrepo, which reads the store.
- **fixture** (the human, 2026-11-25: "The schema registry, together
  with the docs repository, can be considered fixtures of any
  install"; 2026-11-27: "The schema registry is a fixture - fixed
  position for everyone"; 2026-11-26: "I think it is worth to give the
  registry a proper component. Then it is a full participant in the
  ecosystem"): an
  mrepo every install has, at a fixed position, the same for everyone;
  a proper component, addressed, read, logged and tested as any
  mrepo; built from the install's sources ("sources"). Built: the
  schema registry, `local/avro-registry`, deployed by the boot mrepo's
  `boot` hook; the others not yet (`boot`).
- **shortcut**: a position in `main` leading to another mrepo, registered
  as structure in the `avro` layer beside the variant naming `link`;
  `haicc` hops through it.
- **link**: what an mrepo knows of another mrepo, in a layer of its own.
  Of one it deployed: its position in `main` (a folder, `.keep`), its variant and its shortcut
  in the `avro` layer, and its entry in the
  `links` layer's index (the topic `links`, its latest record), at its
  mount point (where it is, its package, its runtime), the managing
  mrepo's, in forward visibility only. In other layers than `main` too
  (the human, 2026-11-28: "we expanded the link concept to other layers
  than just main"): the schema registry linked into an mrepo's `avro`
  layer by the package that defines it (today the working set's), none
  in the registry's own, for its own processing (`base-docs-vision`, "Type
  system").
- **registry**: the install's mrepos, the work folder's `mrepos/`, a
  folder each by its unique URI; for the install's system
  administration. Made at the initial boot, kept by deploy and
  teardown; no mrepo copies it.
- **idempotent**: every action can be repeated; a repeat is allowed and
  may warn; what it does again is the action's own to say
  (`base-docs-hdlc`, "Every action is idempotent").
- **hook**: what an mrepo runs on a status transition, simple
  commands, its own lines; in the package a file a transition
  (`mrepo/runtime/hooks/<transition>.haicc`), in the mrepo one record
  of the topic `runtime/hooks`, the document of its hooks by transition: its runtime starting
  (`boot`, the activations; the boot mrepo's also deploys the schema
  registry, a fixture, first; a line of it that fails stops the
  runtime, nothing taken in); `commission`, after its boot at every start
  (a deploy, a restart), its lines idempotent; its
  service's `initialise` (its setup), `start`, `stop`, `shutdown`;
  `decommission`, at the start of its teardown.
- **lifecycle**: an mrepo's whole: deploy, its `commission`; its
  service, `initialise`, `start` ⇄ `stop`, `shutdown`; its
  `decommission`, teardown. The runtime starts at its deploy and stops
  at its teardown only; what each hook holds is its package's.
- **commission**, **decommission**: the hooks of a deploy's end and a
  teardown's start: what the mrepo does once deployed (its components
  deployed, each commissioned by its own, the cascade; its service
  initialised, started) and before it goes (what it deployed torn down).
  The deploy and the teardown wait for them; a line that fails fails
  them.
- **script**: lines, each a simple command, run where the `haicc` points
  (`haicc <URI> haicc/script <URI> '<lines>'`); a package's, placed by
  a deploy in the work folder's `scripts/`, run by name (`haicc <URI>
  haicc/file <URI> <org>/<package>/<name>`).
- **continuation**: a script a command answers with, to go on with,
  run in the context of the command it continues.
- **docs mrepo**: the install's documentation, every package's pages in
  its store, split on package, read with `info/get`; any other mrepo
  answers about itself.
- **context**: the package a keyword is read in, its name in front
  (`info/get haiccing/base-package-boot/deploy`); a package's keywords
  are its own. A short keyword: the mrepo's own package's, else a choice
  of the packages that have it. Never kept between requests.
- **HDLC**: the haicc delivery lifecycle, how work is done.
- **pair**: a peer run in a Docker container on its own haicc install.
  The host links it (`how: container`) and forwards every command for it
  to it; a platform command acting on it (the boot protocol's) goes to
  the container's platform, which executes it; the container's
  lifecycle is the host's, through Docker. Not built now: its flag,
  `container`, and its deploy come back with the container package.
- **app platform**: an mrepo that deploys its components with the boot
  protocol and adds only what is its own; a component deployed in two
  parts, a plain mrepo first, the platform's side laid on it after.
  SPLectral is one.
- **swarm**: haicc's peer management on a host: a swarm, its master and
  its peers made, each peer registered; not a protocol the peers run.
- **master**: a swarm's first peer: it keeps the swarm's lookup db; one a
  swarm.
- **lookup db**: a swarm's registry, common to its peers: each peer's
  unique URI, where it lives, whether it is active; kept at the master,
  a replica on every peer, read with `rns`.
- **lease**: how long a peer stays active without its `rns` renewing it
  at the master; run out, the peer is quiet.
- **cell**: a peer as a self-contained unit: its own haicc, its own
  `rns`, its own `dispatch`, its own identity, its own log.
- **dispatch**: a command routed to the peer its unique URI names, not
  through shortcuts: resolved in the sender's lookup db, on one machine
  dropped into the peer's inbox folder.
- **log**: a peer's completed requests, a record each, in a topic the
  peer alone writes; a swarm's are read together at its master.
- **plane** (what the vision first called a request realm; the word
  since 2026-11-29): a set of an mrepo's layers under one prefix
  through which requests of one kind arrive and are answered, its own
  inbox and outbox, topics both, over the one processing core
  (`request/pending/default`, `request/execute`, `request/done`). The
  management plane, `haicc`, is the one built: `haicc/inbox`,
  `haicc/outbox`; a platform's traffic gets the platform's
  (`base-docs-vision`, "Request realms"). A record's topic is its
  plane's position (`/haicc/inbox`, `/haicc/outbox`); a `reply` an
  address, the asker's plane outbox by its URI (`/<uri>/haicc/outbox`),
  a job's (`/<uri>/execute/<key>`), the runtime's type request to the
  schema registry (`/<uri>/avro`); never parsed for a parent, a
  subrequest's parent its `parent`.
  Beside the plane's topics, `/haicc/terminal` and `/haicc/pair` are
  reply addresses of what is no mrepo (the terminal, a pair's outside):
  `haicc` is reserved there. Routing by `reply` is not built: every
  reply still goes to the answering mrepo's one outbox
  (`base-docs-vision`, "Request realms").
- **topic**: records in the order they arrived, each with its offset
  (the milliseconds when it arrived, its identity there), a file each
  under it; a setting its topic's latest record. Declared by its
  variant; a folder with none is a folder. An mrepo's `haicc/inbox`,
  `haicc/outbox` and `request/done` are topics, its runtime layer's
  `runtime/identity`, `runtime/service-state` and `runtime/hooks`, and
  the other layers' documents, now records of a topic each: `protocols`,
  `packages/manifest`, `links`, `avro/types`, `avro/registry/link`.
- **variant**: what is at a position, named by its type's URI, in the
  mrepo's `avro` layer (`avro/variants/<position>`): a topic's records'
  type (`haiccing/base-package-runtime/request/stream/record`, a
  stream's record; `runtime/hooks`
  a topic, `haiccing/base-package-runtime/hooks/record`), a folder's
  files' where a folder has one; for code that does not know it, and
  what XPath recognises a topic by, so laid for every topic an action
  reads (`base-docs-avro`, "Data shapes"; `base-docs-xpath`, "Where it
  holds").
- **haici**: human ai continuous improvement, findings from the request
  log, fed back to the HDLC; its protocol records feedback on a command
  (`--flags feedback <text>`: the flag comes back with the haici
  package), the request log its store.
