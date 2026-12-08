# Contributing

Thanks for wanting to improve InterviewAI. It is a free, native Mac copilot: no account, no paywall, no store. Changes that keep it that way, and make it more reliable in a live call, are welcome.

## Before you start

- Open an issue first for anything bigger than a typo. The issue templates ask for the macOS version and, for bugs, what the app was doing when it failed; that detail is what makes a bug fixable.
- Live-session behaviour is the product. A change that touches listening, transcription or the overlay needs a note in the pull request about how it behaved in a real call, not only that it compiles.

## Build and test

You never open Xcode; the toolchain is enough.

```
git clone https://github.com/splashdeluxe/InterviewAI.git
cd InterviewAI
./build.sh --open     # builds and installs into Applications
swift test            # the test suite
```

`./build.sh` on its own installs the app into your Applications folder. The app is unsigned, so the first launch needs a right-click and Open.

## The shape of the repo

- `Sources/InterviewAI` - the app: views, overlay, live session, settings.
- `Sources/InterviewAIKit` - the library under it: audio, transcription plumbing, context and export. Logic that can be tested without the UI belongs here.
- `Package.swift` is the source of truth for targets; `Info.plist.in` feeds the app bundle's plist.
- `MOTION-19.md` records the motion and interaction design decisions. Read it before changing animation or overlay behaviour.

## Rules for every change

- No accounts, no tracking, no paywall mechanics. Keys stay in the Keychain, audio stays on the Mac, and nothing about a user's call leaves their machine by default. A change that weakens that needs a very strong reason, stated up front.
- No new dependency without a reason in the pull request. The app is deliberately close to the system frameworks.
- Keep the voice in user-facing text: plain words, no marketing language.
- One topic per pull request, and say how you tested it: which flow, on which macOS, with which speech engine and provider.
