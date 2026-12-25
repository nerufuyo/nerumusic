<img src=".github/banner.jpg" alt="NeruMusic, the groundwork for a Flutter music player, as a timeline with its equalizer presets, crossfade curves and sleep timers" width="100%">

# NeruMusic

A music player for Flutter with eight equalizer presets, five crossfade curves and a sleep timer from 5 minutes to 2 hours. This is the groundwork: the parts are written, the app itself opens on a static welcome page, and joining the two is the next step.

| Track | In `lib/presentation` | How far it is |
|---|---|---|
| Player | `controllers/audio_player_controller.dart` | written on `just_audio` |
| Search | `controllers/search_controller.dart` | written for the Spotify and YouTube Data APIs |
| Home, library, playlist, artist, now playing | `screens/` | designed, on dummy data |
| Equalizer, crossfade, sleep timer | `controllers/` | keep their settings, not linked to the sound yet |
| Offline downloads | `controllers/offline_content_controller.dart` | simulated |
| Routes for all of it | `navigation/app_router.dart` | written with `go_router` |

**The next step** is to replace the welcome page in `lib/main.dart` with the router. The full plan is in `neru_music_project_plan.md`.

**To run it:** `flutter pub get`, then `flutter run`. If the build complains, `pubspec.yaml` lists `assets/images/` and `assets/icons/`, which are not in the repo.

Search needs `YOUTUBE_MUSIC_API_KEY`, `SPOTIFY_CLIENT_ID` and `SPOTIFY_CLIENT_SECRET` in `.env`. The committed file only has placeholders. `test/widget_test.dart` is still the Flutter counter template.

This project is licensed under the MIT License.
