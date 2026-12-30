# Projects

Fifty. Thirteen arrived by adoption, four moved over from jolt-lang, and thirty-three were
started here.

| project | what it is | arrived by | docs |
|---|---|---|---|
| [raylib-jlt](https://github.com/jlt-commons/raylib-jlt) | [raylib](https://www.raylib.com) bindings that call the system `libraylib` over its C ABI through `jolt.ffi`, with a keyword-argument drawing API on top. Its examples now live in raylib-jolt-demo | adoption | [jlt-commons.github.io/raylib-jlt](https://jlt-commons.github.io/raylib-jlt/) |
| [raylib-jolt-demo](https://github.com/jlt-commons/raylib-jolt-demo) | 187 raylib examples built on raylib-jlt, each one its own small runnable project | started here | [jlt-commons.github.io/raylib-jolt-demo](https://jlt-commons.github.io/raylib-jolt-demo/) |
| [raygui-jlt](https://github.com/jlt-commons/raygui-jlt) | 24 examples of raygui, raylib's immediate-mode GUI library, bound the same way | adoption | [jlt-commons.github.io/raygui-jlt](https://jlt-commons.github.io/raygui-jlt/) |
| [raylib-ios](https://github.com/jlt-commons/raylib-ios) | raylib and SDL2 on a physical iPhone, as portable bytecode with no JIT, since iOS forbids generating code at run time. The platform: host loop, bindings, build and deploy tools | adoption | [jlt-commons.github.io/raylib-ios](https://jlt-commons.github.io/raylib-ios/) |
| [raylib-ios-demo](https://github.com/jlt-commons/raylib-ios-demo) | What runs on raylib-ios: 137 scenes, each a sub-project that builds an iPhone app of its own, plus a gallery app holding them all | started here | [jlt-commons.github.io/raylib-ios-demo](https://jlt-commons.github.io/raylib-ios-demo/) |
| [raylib-android](https://github.com/jlt-commons/raylib-android) | raylib on an Android phone as native arm64 code, with no JVM, Kotlin or Java anywhere in the app. Seventeen scenes under an owner loop of about thirty lines | started here | [jlt-commons.github.io/raylib-android](https://jlt-commons.github.io/raylib-android/) |
| [graviton](https://github.com/jlt-commons/graviton) | A physics game where you place gravitational attractors to steer a ship toward prizes and away from death zones. A Jolt and raylib port of a 2018 ClojureScript game, its field math checked by writ | started here | [the repo](https://github.com/jlt-commons/graviton) |
| [ents](https://github.com/jlt-commons/ents) | [flecs](https://github.com/SanderMertens/flecs) entity component system bindings with a [vybe](https://github.com/pfeodrippe/vybe)-inspired API: components as plain maps, systems and observers over binding vectors | started here | [the repo](https://github.com/jlt-commons/ents) |
| [slipstream](https://github.com/jlt-commons/slipstream) | GPU vector rendering through [Slughorn](https://github.com/AlphaPixel/slughorn): a declarative scene compiler, a reference GLFW renderer, and an incremental glimmer backend with gradients, masks, compositing, SDF/MSDF and shader effects | started here | [the repo](https://github.com/jlt-commons/slipstream) |
| [upbge-jolt](https://github.com/jlt-commons/upbge-jolt) | A Jolt nREPL inside the UPBGE/Blender game engine in place of its Python API, so CIDER, Calva or Cursive can evaluate against the running editor or game | started here | [the repo](https://github.com/jlt-commons/upbge-jolt) |
| [glitter-core](https://github.com/jlt-commons/glitter-core) | The natives-free two-thirds of glitter: the Replicant-style reconciler and `IRender`/`IMemory` protocols, with no toolkit dependency at all. What glitter, glitter-uikit, and uikit-demo all build on | started here | [jlt-commons.github.io/glitter-core](https://jlt-commons.github.io/glitter-core/) |
| [glitter](https://github.com/jlt-commons/glitter) | A [Replicant](https://codeberg.org/cjohansen/replicant)-style GTK4 renderer built on glitter-core: one state atom, a pure `state -> hiccup` view, event handlers as data | adoption | [jlt-commons.github.io/glitter](https://jlt-commons.github.io/glitter/) |
| [glitter-gl](https://github.com/jlt-commons/glitter-gl) | OpenGL geometry, matrices and shaders for glitter, plus a `:gl-area` widget to draw them in | adoption | [jlt-commons.github.io/glitter-gl](https://jlt-commons.github.io/glitter-gl/) |
| [glitter-uikit](https://github.com/jlt-commons/glitter-uikit) | the same renderer model driving native macOS `NSView` widgets through AppKit, rather than GTK4 | adoption | [jlt-commons.github.io/glitter-uikit](https://jlt-commons.github.io/glitter-uikit/) |
| [uikit-demo](https://github.com/jlt-commons/uikit-demo) | A demo of glitter-uikit: a hub of live example windows (counter, currency converter, live FX, particle toy) built as a real macOS app bundle | started here | [jlt-commons.github.io/uikit-demo](https://jlt-commons.github.io/uikit-demo/) |
| [nexus-jolt](https://github.com/jlt-commons/nexus-jolt) | A Jolt port of [nexus](https://codeberg.org/cjohansen/nexus): data-driven action/effect/placeholder dispatch, used today by the glitter family | started here | [jlt-commons.github.io/nexus-jolt](https://jlt-commons.github.io/nexus-jolt/) |
| [ftxui-jolt](https://github.com/jlt-commons/ftxui-jolt) | A reagent-style API over [FTXUI](https://github.com/ArthurSonzogni/FTXUI), the C++ terminal UI library: components as functions returning hiccup, rendered through FTXUI's own event loop, focus handling and mouse support | started here | [the repo](https://github.com/jlt-commons/ftxui-jolt) |
| [glimmer-bui](https://github.com/jlt-commons/glimmer-bui) | A backend for [glimmer](https://github.com/jolt-lang/glimmer) over [BUI](https://github.com/ppmpreetham/BUI), Blender's UI as a standalone C library: panels, number sliders, color swatches, with damage-driven rendering that costs nothing while idle | started here | [the repo](https://github.com/jlt-commons/glimmer-bui) |
| [cui-jolt](https://github.com/jlt-commons/cui-jolt) | Bindings for [CUI](https://github.com/yappologistic/CUI), about 150 native UI components for C, with the whole API generated from its headers | adoption | [the repo](https://github.com/jlt-commons/cui-jolt) |
| [jolt-skald](https://github.com/jlt-commons/jolt-skald) | Native desktop GUIs rendered by [Skald](https://github.com/BuLEEto/Skald), the Elm-architecture GUI framework for Odin | adoption | [the repo](https://github.com/jlt-commons/jolt-skald) |
| [ebb](https://github.com/jlt-commons/ebb) | A port of [missionary](https://github.com/leonoel/missionary): composable tasks and flows with real cancellation and glitch-free dataflow, running on Chez fibers | started here | [jlt-commons.github.io/ebb](https://jlt-commons.github.io/ebb/) |
| [ensemble](https://github.com/jlt-commons/ensemble) | Erlang processes and the OTP behaviours on Jolt's native fibers: links, monitors, selective receive, `gen_server`, `gen_statem` and supervisors | started here | [the repo](https://github.com/jlt-commons/ensemble) |
| [tapestry](https://github.com/jlt-commons/tapestry) | Structured concurrency, where a unit of work is a derefable fiber carrying its result, errors, timeouts and cancellation. A port of [teknql/tapestry](https://github.com/teknql/tapestry) onto `core.async` | from jolt-lang | [the repo](https://github.com/jlt-commons/tapestry) |
| [duratom](https://github.com/jlt-commons/duratom) | A durable atom that writes every change through to a pluggable backend. A port of [jimpil/duratom](https://github.com/jimpil/duratom) | from jolt-lang | [the repo](https://github.com/jlt-commons/duratom) |
| [warden](https://github.com/jlt-commons/warden) | Circuit breaker, retry, rate limiter, bulkhead, time limiter and cache, with [resilience4j](https://github.com/resilience4j/resilience4j)'s semantics in plain Clojure | started here | [the repo](https://github.com/jlt-commons/warden) |
| [plumeria](https://github.com/jlt-commons/plumeria) | A keep-alive HTTP/1.1 server that runs each connection on its own Jolt fiber, so handlers make plain blocking calls while the sockets underneath stay non-blocking | adoption | [jlt-commons.github.io/plumeria](https://jlt-commons.github.io/plumeria/) |
| [h2o-jolt](https://github.com/jlt-commons/h2o-jolt) | A Ring adapter over the [h2o](https://github.com/h2o/h2o) HTTP server, serving HTTP/1.1 and HTTP/2 in cleartext or over TLS | started here | [the repo](https://github.com/jlt-commons/h2o-jolt) |
| [instaparse](https://github.com/jlt-commons/instaparse) | [instaparse](https://github.com/Engelberg/instaparse) on Jolt: parsers from EBNF or ABNF grammars, including left-recursive and ambiguous ones | from jolt-lang | [the repo](https://github.com/jlt-commons/instaparse) |
| [mulog](https://github.com/jlt-commons/mulog) | The published [mulog](https://github.com/BrunoBonacci/mulog) 0.9.0, with the Java classes it bundles supplied by portable Jolt registrations | from jolt-lang | [the repo](https://github.com/jlt-commons/mulog) |
| [aws-api-jolt](https://github.com/jlt-commons/aws-api-jolt) | The unmodified [cognitect aws-api](https://github.com/cognitect-labs/aws-api) Maven release running on Jolt. It supplies an HTTP client and a host-class declaration, and nothing is forked | started here | [the repo](https://github.com/jlt-commons/aws-api-jolt) |
| [clj-to-ys](https://github.com/jlt-commons/clj-to-ys) | Translates Clojure source into idiomatic [YS (YAMLScript)](https://yamlscript.org), built on the instaparse port | started here | [the repo](https://github.com/jlt-commons/clj-to-ys) |
| [jolt-openldk](https://github.com/jlt-commons/jolt-openldk) | Java libraries from Jolt with no JVM, by loading SBCL with [OpenLDK](https://github.com/atgreen/openldk) into the Jolt process and calling across a small C shim. Alpha | started here | [the repo](https://github.com/jlt-commons/jolt-openldk) |
| [dodeca](https://github.com/jlt-commons/dodeca) | A port of [A5](https://github.com/felixpalmer/a5), the equal-area pentagonal discrete global grid: indexing, the cell hierarchy, cell measures and grid disks | started here | [the repo](https://github.com/jlt-commons/dodeca) |
| [buzz-parse](https://github.com/jlt-commons/buzz-parse) | An HTML parser built on [lexbor](https://github.com/lexbor/lexbor), with [crouton](https://github.com/weavejester/crouton)'s API plus CSS selectors and fragment parsing | started here | [the repo](https://github.com/jlt-commons/buzz-parse) |
| [jotdown](https://github.com/jlt-commons/jotdown) | A dependency-free Markdown parser for CommonMark and GitHub's extensions, with hiccup or HTML output. A port of [flowdown](https://github.com/localixai/flowdown) | started here | [the repo](https://github.com/jlt-commons/jotdown) |
| [yyjson-jolt](https://github.com/jlt-commons/yyjson-jolt) | JSON over the [yyjson](https://github.com/ibireme/yyjson) C library, with a `clojure.data.json`-shaped API | adoption | [the repo](https://github.com/jlt-commons/yyjson-jolt) |
| [minisign-jolt](https://github.com/jlt-commons/minisign-jolt) | [minisign](https://github.com/jedisct1/minisign) signatures: generate keys, sign and verify, with files the minisign CLI reads and writes | adoption | [the repo](https://github.com/jlt-commons/minisign-jolt) |
| [writ](https://github.com/jlt-commons/writ) | Checks plain Clojure against a spec of what the code is for: signatures, plus laws run through test.check. Built as a gate for code an LLM writes | started here | [the repo](https://github.com/jlt-commons/writ) |
| [lev](https://github.com/jlt-commons/lev) | A decision engine that answers typed questions about a state with calibrated probabilities, using small encoder models or a GGUF chat model through llama.cpp | started here | [the repo](https://github.com/jlt-commons/lev) |
| [augur](https://github.com/jlt-commons/augur) | Statistics for forecasting and learning from outcomes: online Bayesian posteriors with forgetting, calibration, logistic hazards, change-point detection and forecast scoring | started here | [the repo](https://github.com/jlt-commons/augur) |
| [wanderlust](https://github.com/jlt-commons/wanderlust) | Discrete optimization with no dependencies: describe a problem as a map and search it with annealing, tabu, parallel tempering and other local-search strategies, async if you like | started here | [the repo](https://github.com/jlt-commons/wanderlust) |
| [jolt-metrics](https://github.com/jlt-commons/jolt-metrics) | Code metrics for Clojure, Jolt and Scheme, led by a ranked refactoring queue. Every metric is checked against a writ spec | started here | [the repo](https://github.com/jlt-commons/jolt-metrics) |
| [is-jolt-fast-yet](https://github.com/jlt-commons/is-jolt-fast-yet) | Benchmarks tracking how Jolt performs against JVM Clojure, babashka and jank over time. A fork of [is-jank-fast-yet](https://github.com/kylc/is-jank-fast-yet) | adoption | [jlt-commons.github.io/is-jolt-fast-yet](https://jlt-commons.github.io/is-jolt-fast-yet/) |
| [overseer](https://github.com/jlt-commons/overseer) | A local-first agent loop: sensors watch the screen, camera or clipboard, lev decides, and a Jolt function acts on the answer | started here | [the repo](https://github.com/jlt-commons/overseer) |
| [jolt-lsp](https://github.com/jlt-commons/jolt-lsp) | A language server and agent toolset for Jolt projects: one pure engine over an in-memory index, with MCP, JSON CLI and LSP as thin transports | started here | [the repo](https://github.com/jlt-commons/jolt-lsp) |
| [jolt-nrepl-mcp](https://github.com/jlt-commons/jolt-nrepl-mcp) | An MCP server, written in Jolt, that gives a coding agent a persistent nREPL session: evaluate, reload, run tests, repair syntax and make structural edits | started here | [the repo](https://github.com/jlt-commons/jolt-nrepl-mcp) |
| [jolt-skills](https://github.com/jlt-commons/jolt-skills) | Agent skills for building on the jolt-lang and jlt-commons stack, from projects and FFI to web, data, GUI, games and concurrency | started here | [the repo](https://github.com/jlt-commons/jolt-skills) |
| [jolt-kimi-plugin](https://github.com/jlt-commons/jolt-kimi-plugin) | A Kimi Code plugin, written in Jolt, that evaluates in a persistent Jolt nREPL session | started here | [the repo](https://github.com/jlt-commons/jolt-kimi-plugin) |
| [jolt-claude-plugin](https://github.com/jlt-commons/jolt-claude-plugin) | A Claude Code plugin that runs jolt-lsp after every edit of a Clojure file, repairing a dropped paren where it can and reporting what it can't | started here | [the repo](https://github.com/jlt-commons/jolt-claude-plugin) |
| [yeesun](https://github.com/jlt-commons/yeesun) | Finds outdated dependencies in Jolt projects and updates them in place. A standalone binary that began as a fork of [antq](https://github.com/clj-commons/antq) | adoption | [the repo](https://github.com/jlt-commons/yeesun) |

The thirteen adopted ones were transferred, so their stars, issues and history came with
them, and the old URLs still redirect. The first six were raylib-jlt, raygui-jlt,
raylib-ios, glitter, glitter-gl and glitter-uikit. plumeria, yeesun, is-jolt-fast-yet,
cui-jolt, jolt-skald, yyjson-jolt and minisign-jolt followed. Two of those have an earlier
life elsewhere: yeesun began as a fork of antq, and is-jolt-fast-yet as a fork of
is-jank-fast-yet.

Four came from [jolt-lang](https://github.com/jolt-lang): instaparse, tapestry, duratom
and mulog. They are Jolt ports of established Clojure libraries that Jolt's author made
inside the language organization, then transferred here once the split described below
was agreed. Their `jolt-lang/...` URLs redirect.

Thirty-three were started here rather than adopted, by two different people. Jolt's author
started twenty-six of them. The first eight were raylib-android, ebb, ftxui-jolt, ensemble,
writ, lev, clj-to-ys and graviton, and since October eighteen more have followed: ents,
slipstream, upbge-jolt, glimmer-bui, dodeca, augur, jolt-metrics, overseer,
buzz-parse, h2o-jolt, warden, jotdown, wanderlust, and five pieces of agent and editor tooling in
jolt-lsp, jolt-nrepl-mcp, jolt-skills, jolt-kimi-plugin and jolt-claude-plugin. A different maintainer started the other seven. glitter-core, uikit-demo and
nexus-jolt were extracted from glitter to fix the "GTK4 required even though it's never
called" limitation glitter-uikit and glitter-gl's own READMEs had named as future work
(see [jlt-commons/meta#1](https://github.com/jlt-commons/meta/issues/1) for the
proposal). raylib-jolt-demo and raylib-ios-demo took the examples out of raylib-jlt and
raylib-ios, so those two repos now hold only the bindings and the platform. aws-api-jolt
and jolt-openldk are the other two.

Fourteen of the fifty publish through the shared engine, and is-jolt-fast-yet has a
results page of its own. The rest are recent enough that their documentation is still the repo README.

raylib-ios and raylib-ios-demo each carry a `NOTICE` worth reading before a fork. Both
are EPL 2.0, but three scenes come from
[jasalt/jolt-android-experiment](https://github.com/jasalt/jolt-android-experiment) under
MIT, and the raylib ports keep their zlib terms. The `NOTICE` says which files carry
which licence.

## The wider ecosystem

This table is only what's hosted in this organization. For the official jolt-lang
libraries, JVM and Clojure compatibility, docs and tooling beyond it, see
[awesome-jolt](https://github.com/jlt-commons/awesome-jolt), a community-maintained
curated list, itself published through docs-engine at
[jlt-commons.github.io/awesome-jolt](https://jlt-commons.github.io/awesome-jolt/).

## Why raylib-jlt and raygui-jlt first

They are the shape the adoption track was written for. Both were personal
projects under one account, both were working and used, and both would have gone
quiet the month their author got busy with something else. Nothing was wrong with
them, which is rather the point: a project does not need to be in trouble to be
better off somewhere it can outlive one person's free time.

Moving them was a community decision rather than a unilateral one. The idea was
put to the Jolt channel first, modelled openly on
[clj-commons](https://github.com/clj-commons), and it had support before any
repository moved.

That includes Jolt's own author, Dmitri Sotnikov, who put the split plainly:

> the official org is already starting to get a bit crowded, and it probably
> would be best to keep bare essentials there like time, and then move the rest
> to the commons

So the two organizations are halves of one arrangement the language's author
suggested, and four [jolt-lang](https://github.com/jolt-lang) projects have since moved
here on that basis. It runs the other way as well. Twenty-six projects were started in this
organization by the same author, beginning with ebb and raylib-android. These two adoptions
were the first test of the arrangement, and the reason the adoption track leads rather
than incubation.

## What this organization does

Hosting is the least of it. Anyone can host a repository.

What a project gets here is a set of decisions already made, so its maintainer
does not have to make them alone:

- **A documentation site, built and published for you.** Write markdown and a
  short config file; [docs-engine](https://github.com/jlt-commons/docs-engine)
  does the rest, and CI deploys on merge. raylib-jlt and raygui-jlt both moved
  onto it and neither maintains a generator. Using it is optional, and a project
  that prefers its own generator, or just a README, is welcome to keep that.
- **Shared conventions, arrived at once.** How an example is registered, what a
  gate checks, how counts stay honest across a README and a gallery. These are
  small decisions individually and tedious to keep relitigating.
- **Somewhere to put the hard-won specifics.** Jolt is young and its FFI moves
  fast. When someone works out what a struct actually costs across the ABI, that
  belongs where the next person will find it.

That is the leading part, and it is deliberate. This organization sets a floor
for what a Jolt library looks like and then helps projects reach it, which is a
job someone has to do while the language is this young. Projects arriving with a
tired maintainer and projects arriving on their first day both get the same
footing.

It also leaves a language team's attention on the language. Keeping the
ecosystem's libraries somewhere adjacent, with their own conventions and their
own release cadence, is how clj-commons has served Clojure for years, and the
same arrangement looks right here.

## What goes here

Each accepted project gets a row: what it is, who maintains it, and whether it
arrived by adoption or was started here. Each one keeps its own repository and
publishes its own documentation at `jlt-commons.github.io/<repo>/`, so a
project's releases never wait on this site.

## Getting the next one listed

Still the interesting part, and still open to anyone.

- **An existing Jolt library that needs a new home.** See the
  [adoption checklist](https://github.com/jlt-commons/meta/blob/main/PROPOSING.md).
  We ask the current owner first, every time, and prefer a transfer over a fork.
- **A port of a Clojure library that Jolt does not have yet.** The
  [jolt-lang](https://github.com/jolt-lang) organization already ports quite a
  few, so check there first, then propose what is missing.
- **Something new.** A real gap and one willing maintainer is the whole bar.

Adoption is not a takeover. If you maintain something in Jolt and want it to
carry on without you having to, that is exactly the conversation to start.

[Open an issue](https://github.com/jlt-commons/meta/issues) and it gets read.
