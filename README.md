# OpenMusic

OpenMusic is an Android music player bringing a unified library and playback experience together with multiple music catalogues.

## Included upstream source projects

- **OuterTune** — primary Android application foundation, local music library, playlists, queue, lyrics and player UI.
- **InnerTune** — upstream project that OuterTune is forked from. Its implementation lineage and required attribution are retained through OuterTune; it is not duplicated as a second application.
- **SaavnMp3-Android** — JioSaavn catalogue and streaming source, being adapted into the unified app.

NewPipe is intentionally excluded. It will live in a separate repository.

## Source checkout

Clone with submodules:

```bash
git clone --recurse-submodules https://github.com/Joe-cell-ai/OpenMusic.git
```

If the repository was cloned without submodules:

```bash
git submodule update --init --recursive
```

## Integration status

The upstream source repositories are tracked as submodules so their original histories and licence files remain intact. They are not yet a single buildable Android application. The integration work must consolidate the application entry point, package/application ID, navigation, media session, playback queue, dependency versions, manifests and resources before an APK can be considered complete.

See [SOURCE_INTEGRATION.md](SOURCE_INTEGRATION.md) for source mapping, licence obligations and integration boundaries.

## Licence

This combined distribution contains components under different licences. OuterTune and its InnerTune-derived code are GPL-3.0; SaavnMp3-Android is MIT-licensed. Preserve each upstream licence and copyright notice. Distribution of a combined derivative must comply with all applicable licence terms. See the upstream repositories and their licence files for authoritative terms.
