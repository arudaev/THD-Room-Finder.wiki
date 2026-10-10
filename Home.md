# THD Room Finder

Find a free study room at THD and see how long it stays free. The current v2 app uses one **React + TypeScript** codebase for the web PWA and Capacitor Android. Earlier native Android/iOS apps are preserved under `v1-native`; iOS is not currently scaffolded.

- [Use the app](https://thd-room-finder.vercel.app/)
- [Repository and current setup](https://github.com/arudaev/THD-Room-Finder)
- [Architecture](Architecture.md), [current features](App-Features.md), and [contribution guidance](Contributing.md)

Availability comes from public THabella schedules filtered to teaching-eligible rooms. It is not a reservation or confirmation of an unlocked door. Browsing needs no account or stateful application backend.

## Product exploration

Start with [Product direction](Product-Direction.md). The selected plan builds semester-time usefulness without replacing myTHD:

- [Market research](Market-Research.md)
- [Focus/event interaction research](Interaction-Research.md)
- [Scope decision history](Product-Options.md)
- [Lightweight PWA, scale and abuse-cost planning](Operating-Envelope.md)
- [Map reuse and campus expansion](Map-Expansion.md)
- [Focus sessions and shared presence](Focus-and-Presence.md)
- [User stories](User-Stories.md)
- [Roadmap and experiments](Product-Roadmap.md)
- [Future architecture](Future-Architecture.md)
- [Design session brief](Design-Session-Brief.md)
- [Open-source collaboration](Open-Source-Collaboration.md)

The selected first milestone is individual focus and cohort-aware room discovery. GitHub planning is authorized and configured; feature implementation follows tracked issues. See [project charter](https://github.com/arudaev/THD-Room-Finder/blob/main/PROJECT-CHARTER.md) and [delivery setup](Delivery-Setup.md).

## Documentation status

The wiki is a separate Git submodule. Some setup, delivery, installation and API pages still contain v1-specific instructions; use the repository README, CLAUDE.md and AGENTS.md for current commands. Old release commands are not agent authorization. Historical-page cleanup is separate from this research.
