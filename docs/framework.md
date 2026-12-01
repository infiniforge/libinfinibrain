# Framework integration

## Place in the InfiniForge framework

InfiniForge is a collection of independent Android applications, reusable
libraries, and canonical assets. A library is a linked dependency with a public
API, not an application. Applications own their entry points, UI, lifecycle,
permissions, settings, and user data. No component may depend on a sibling app's
source or build output. The [ecosystem map](ECOSYSTEM.md) records the component
inventory; concrete pins belong in each consumer's build and lock files.

Third-party SDKs and engines should remain unchanged at their upstream pins.
Implement integration in our own adapters and build configuration. Optional
backends need explicit capability and failure results rather than pretending
unsupported behavior works.

## Brain's boundary

Brain is the planned AI integration library. It will expose provider-neutral
requests and results while backend adapters translate documented provider
protocols. The host app chooses which operation to offer and supplies its
configuration; Brain does not own app UI or a hidden global conversation store.

Speech recognition and synthesis belong in libinfinigab. A host may compose
Brain and Gab for a voice workflow without making either library an app or
forcing one to depend on the other. No such dependency is declared yet.

## Planned contract and modules

| Area | Intended responsibility | Status |
| --- | --- | --- |
| Portable contracts | Requests, responses, capability descriptors, errors, cancellation | Planned |
| Backend adapters | Provider-specific transport or local runtime integration | Planned; none selected |
| Optional Android support | Lifecycle-friendly integration with host-owned configuration | Planned |
| Host application | UI, conversation persistence, credentials and user actions | Outside library ownership |

Keep streaming versus complete responses explicit. Distinguish cancellation,
unavailable backend, unsupported operation, and provider errors. Model names,
limits, and capabilities must come from the configured adapter rather than a
hard-coded universal model list. These are design requirements, not available
classes or a stable API.

## Toolchain and standalone work

Kotlin/JVM contracts and a Gradle build are the intended fit with the suite;
exact module names, JVM target and backend dependencies remain to be selected.
For implementation, document the required JDK (the suite commonly uses 17 or 21),
Gradle wrapper checksum, any Android SDK requirement, exact provider/runtime pins,
and standalone build/test commands. Portable contracts should not require an
Android app checkout. There is currently no build to invoke.

The first implementation should support one explicit host workflow and one
adapter before claiming broader provider coverage. Add cancellation and error
fixtures against that public contract and record actual backend validation.

## License and validation

Original project content is covered by [the scoped MIT license](../LICENSE.md).
That grant does not relicense future third-party providers, engines, models,
voices, fonts or artwork. Record their notices and distribution conditions with
the dependency pins before bundling them.

Only documentation and inventory validation apply to the current repository.
There are no implementation test results, device checks or supported backends
to infer from the existence of these files.
