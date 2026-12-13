# Source integration record

## Product boundary

OpenMusic combines three music-source projects. NewPipe is excluded completely and must not be added as a submodule, Gradle dependency, source package or service in this repository.

## Upstream source mapping

| Upstream | Pinned source | Intended role | Licence |
|---|---|---|---|
| OuterTune | https://github.com/OuterTune/OuterTune (default branch: `lite`) | Primary Android app foundation: Material UI, local library, playlists, queue, lyrics, playback and media controls | GPL-3.0 |
| InnerTune | https://github.com/z-huang/InnerTune (default branch: `dev`) | Upstream lineage of OuterTune; use as reference for YouTube Music provider implementation and attribution, not as a second application module | GPL-3.0 |
| SaavnMp3-Android | https://github.com/Harshshah6/SaavnMp3-Android (default branch: `master`) | JioSaavn catalogue/search/streaming implementation to adapt behind a provider interface | MIT |

OuterTune identifies itself as forked from InnerTune. Therefore, adding InnerTune as a second full app would duplicate much of the same code and create avoidable conflicts. InnerTune is retained as an upstream reference and attribution source rather than copied twice.

## Required unified architecture

- One Android application ID, manifest, launcher activity and navigation graph.
- One playback engine/media session and one queue, with provider-specific item resolvers.
- A common track/album/artist/playlist model. Provider IDs and source identifiers must be retained so items can be resolved by the correct provider.
- OuterTune local-library and player functionality remains the primary foundation.
- YouTube Music search and streaming remain in the OuterTune/InnerTune-derived provider path.
- JioSaavn search, album/artist catalogue and stream resolution are adapted from SaavnMp3-Android behind the common provider boundary.
- Provider failures must not crash the shared player; unavailable streams should report a recoverable playback error.
- Do not merge two independent application manifests, application classes, notification services or media sessions unchanged.

## Licence and attribution requirements

- Keep the full GPL-3.0 licence and applicable copyright notices for OuterTune and the InnerTune-derived portions.
- Keep the MIT licence and copyright notice for SaavnMp3-Android.
- Include corresponding source and build scripts when distributing a combined GPL-3.0 derivative, and satisfy GPL source-offer and notice requirements.
- Keep upstream attribution and project disclaimers. Do not imply endorsement by YouTube, Google, JioSaavn or the upstream maintainers.
- Re-check each upstream repository's current licence and notices before release; this document is an integration record, not legal advice.

## Current implementation status

The source repositories are tracked as Git submodules. This makes their source trees available after a recursive clone while preserving upstream history. It does **not** by itself make their independent Android applications one integrated app.

No unified provider adapter, shared player integration, merged manifest, consolidated Gradle build or verified APK is claimed by this initial source-import commit. Those must be implemented and tested before calling the merge complete.
