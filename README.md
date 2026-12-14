<a href="https://mihirruwala.cv"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark-v8.svg"><img src="assets/header-light-v8.svg" width="100%" alt="Mihir Ruwala. I build for the web and iOS, and study why people trust AI."></picture></a>

Second-year CSE student at VIT Vellore. Frontend is where I'm happiest: I'll happily spend an evening on one transition. The rest of the time I'm reading about why people believe (or don't believe) what an AI tells them.

### Things I've made

- **[DUO](https://github.com/mihirruwala/Duo)**: a private space for two. End-to-end encrypted calls and chat, plus [DUO Control](https://chromewebstore.google.com/detail/duo-control/dladgepdjenmmkehkknjilppcmofaaei), a consent-based tab handover on the Chrome Web Store. [duoforyou.cv](https://www.duoforyou.cv)
- **[Barça Lab](https://github.com/mihirruwala/more-than-a-hack)**: More Than A Hack 2027, team of four. Labels ball possession for every frame of a match from tracking data, with a Kalman filter and a three-state HMM. 0.484 spellF1 on two open Metrica matches vs 0.408 for the baseline. (Yes, that's why the pitch is up there.)
- **[DeepTrace](https://github.com/mihirruwala/DeepTrace)**: a deepfake and AI-face detector for video and photos, [live on Hugging Face Spaces](https://huggingface.co/spaces/ruwalamihir/deepfake_detector). It shows heatmaps of the evidence and publishes its error rates: on my test set it wrongly flagged 2 of 88 real videos and caught 45 of 75 fakes.
- **[D-Mesh](https://mihirruwala.cv/work/dmesh/)**: offline SOS messaging over MultipeerConnectivity on iOS. Field-tested on three iPhones across different floors: 337 of 371 messages reached the rescue station, some relayed through a second phone.
- **[PERSONAX](https://github.com/mihirruwala/personax)**: free personality, reasoning and judgement tests that run entirely in your browser, [live here](https://personaxtest.vercel.app). The first version made up its user numbers and accuracy figures, so I rebuilt it: Big Five scores are now percentiles against 19,605 people who answered the same questions, shown as a likely range instead of one falsely exact number.

### Research

- **[Detection Without Legitimacy](https://ssrn.com/abstract=7707818)** (SSRN, Nov 2026): how India, Singapore and Malaysia are deciding who gets to call AI content fake, from 40+ days of conversations with researchers in Kuala Lumpur and Singapore. [Read the essay](https://mihirruwala.cv/writing/detection-without-legitimacy/).

### Open source

Bugs I found by running Swift's linters and formatters on real packages, then building and testing what came out:

- **SwiftFormat** [#2976](https://github.com/nicklockwood/SwiftFormat/pull/2976) (merged): `redundantPublic` removed `public` from members of `@usableFromInline` types, which broke the build of Apple's swift-http-types.
- **SwiftFormat** [#2979](https://github.com/nicklockwood/SwiftFormat/pull/2979) (merged): `testSuiteAccessControl` made a shared `XCTestCase` base class's helpers `private` when its subclasses lived in other files. On CollectionConcurrencyKit that ended in 33 build errors. A follow-up, [#2983](https://github.com/nicklockwood/SwiftFormat/pull/2983) (merged), stopped the same rule from writing `fileprivate(set) private var`, which doesn't compile.
- **SwiftFormat** [#2986](https://github.com/nicklockwood/SwiftFormat/pull/2986) (merged): `noExplicitOwnership` removed `consuming` from parameters whose noncopyable type sat behind a `typealias` or an `Optional`, which broke swift-collections' `RigidDeque`.
- **SwiftFormat** [#2984](https://github.com/nicklockwood/SwiftFormat/pull/2984) (merged): `preferLazyMap` made a `map` lazy even when its closure read a variable the consumer changed, so `[1, 2, 3].map { $0 + offset }.reduce(...)` returned 9 instead of 6 after formatting.
- **swift-format** [#1360](https://github.com/swiftlang/swift-format/pull/1360) (in review): removing a `return` left a blank line behind, so formatting the same file twice gave two different results.
- **SwiftLint** [#7015](https://github.com/realm/SwiftLint/pull/7015) (in review): autocorrect deleted `@escaping` when a closure was passed on with `try` or `await`, and the code stopped compiling. SwiftLint's own check found it also clears two false warnings in Nimble.
- **SwiftLint** [#7014](https://github.com/realm/SwiftLint/pull/7014) (in review): an opt-in setting so `explicit_type_interface` also checks `if let` and `guard let` bindings.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/building-dark.svg"><img src="assets/building-light.svg" width="100%" alt="One Useful Thing: which tool I'm building this fortnight and which day of fourteen it is on. Updated daily."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/pitch-dark.svg"><img src="assets/pitch-light.svg" width="100%" alt="My contribution graph drawn as a football pitch; a player dribbles the ball through every day I committed and scores."></picture>

---

Swift, Python, TypeScript, Next.js, Supabase, Figma · [mihirruwala.cv](https://mihirruwala.cv) · [LinkedIn](https://www.linkedin.com/in/mihirruwala/) · [Medium](https://medium.com/@ruwalamihir)
