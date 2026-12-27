# NOVA Subs

A fork of [NOVA Video Player](https://github.com/nova-video-player/aos-AVP) (6.6) for one way of watching: downloaded
series and films from a USB drive or the home network, on an Android TV box, with nothing but a remote, in the original
language with subtitles. It installs next to the original as `org.courville.nova.subs`.

[По-русски ниже](#по-русски)

## Why this fork

NOVA is a player built around a library: it scans the videos, finds titles and posters online and offers them by genre
and year. That is good for a collection of films. It is in the way when all you want is to open the folder with the
series on the USB drive and go on with the next episode.

This fork is for that second case:

- **Files first.** The main screen has the favorite folders, the storages and the settings, nothing else.
- **Few presses.** Everything is reachable with the arrows, OK and Back of a simple remote. The application opens in the
  last folder, on the right episode, and one press plays it.
- **Subtitles as they are needed for watching in the original language.** The full track is chosen instead of the signs,
  the text can go to the top of the screen, and its look is changed while watching.

The player itself, with its hardware decoding, audio formats and network access, is that of NOVA.

## Where the code is

The code is in three repositories, all on the branch `v6.6`:

| Repository | What is in it |
|---|---|
| **NOVASubs** (this one, a fork of `aos-avos`) | the native player: how subtitles are drawn |
| [aos-Video](https://github.com/pozhydaiev7/aos-Video) | the application: screens, settings, favorites |
| [aos-MediaLib](https://github.com/pozhydaiev7/aos-MediaLib) | the media library: indexing, network |

Everything else comes from the original project unchanged.

## Added

- **Position of the subtitles**: bottom of the screen, top of the picture, or top of the screen over the black bar.
- **Appearance**, changed from the remote while the video plays or is paused: font (five families with Cyrillic are
  included), size, bold, italic, color, opacity, outline, shadow, background. For text subtitles; image subtitles
  (PGS, VobSub) can only be resized and moved.
- **Full subtitles or signs only**: the wanted type is chosen by itself, by the forced flag, the track title, the file
  name, or the number of lines of external files. The list of tracks says which is which.
- Lines that follow each other without a pause no longer jump to another height.
- **Favorites**: hold OK on a drive or a folder, local or on the network. Drives are remembered by their id, so another
  USB port does not matter.
- **Return to the last folder**: the application opens where the last video was started from, with the focus on the
  file to continue with, or on the next one if that was watched to its end.
- OK on a file plays it from where it was left; hold OK for its details.
- **Watched marks** on files: a half filled circle for started, a check for watched.

## Removed

- Looking up titles, posters and descriptions, online and in `.nfo` files. Files are shown under their own names.
- The library screens of the TV interface: movies, shows, animations, collections, recently added and played, lists,
  search, with their rows on the Android TV home screen.
- The microphone permission, which only the voice search needed.

## Build

Get the sources of NOVA with its `repo` manifest as described in
[aos-AVP](https://github.com/nova-video-player/aos-AVP), put this into `.repo/local_manifests/novasubs.xml` and sync:

```xml
<manifest>
  <remote name="novasubs" fetch="https://github.com/pozhydaiev7" />
  <remove-project name="aos-avos" />
  <remove-project name="aos-Video" />
  <remove-project name="aos-MediaLib" />
  <project path="native/avos" name="NOVASubs" remote="novasubs" revision="v6.6" />
  <project path="Video" name="aos-Video" remote="novasubs" revision="v6.6" />
  <project path="MediaLib" name="aos-MediaLib" remote="novasubs" revision="v6.6" />
</manifest>
```

```
make native_libnativehelper
make native_avos_full
cd Video
./gradlew -Puniversal -Pabi=armeabi-v7a assembleManageexternalstorageRelease
```

Without `-Pabi` the package holds the libraries of all four processors. The variant `manageexternalstorage` asks for
access to all files: without it Android hides `.srt` and `.ass` files on a USB drive from the player.

## По-русски

Форк [NOVA Video Player](https://github.com/nova-video-player/aos-AVP) 6.6 для просмотра скачанных сериалов и фильмов с
USB-диска или из домашней сети на приставке Android TV: с одного пульта, в оригинале и с субтитрами. Ставится рядом с
обычной Nova.

**Зачем он сделан.** Nova построена вокруг медиатеки: сканирует видео, ищет в интернете названия и постеры, раскладывает
по жанрам и годам. Это удобно для коллекции фильмов, но мешает, когда нужно просто открыть папку с сериалом на диске и
включить следующую серию. Здесь на первом месте файлы, как можно меньше нажатий на пульте и субтитры, удобные для
просмотра в оригинале. Сам плеер (аппаратное декодирование, форматы звука, работа с сетью) остался от Nova.

**Добавлено:** позиция субтитров (низ экрана, верх видео, верх экрана); шрифт, размер, цвет, контур, тень и фон прямо
во время просмотра; автовыбор полных субтитров или только надписей; избранные папки; возврат в последнюю папку с
фокусом на нужной серии; запуск видео одним нажатием; отметки «начато» и «просмотрено» у файлов.

**Убрано:** поиск названий, постеров и описаний в интернете (файлы видны под своими именами); разделы «Фильмы»,
«Сериалы», «Мультфильмы», «Коллекции», «Добавленные», «Просмотренные», списки и поиск; запрос доступа к микрофону.

## License

Apache License 2.0, like the original; see `LICENSE.txt`. NOVA is made by Courville Software and its contributors and is
itself a fork of Archos Video Player Community Edition. This fork is not affiliated with them. The fonts included in
`aos-Video` keep their own licenses, see `assets/subtitle_fonts_licenses` there.

---

### avos

This git repo is part of the open source project Archos Video Player Community Edition, 
a video player software for Android.

You can find the parent application, 
[Archos Video Player](https://play.google.com/store/apps/details?id=com.archos.mediacenter.video) 
on Google Play. 

avos is the native video player core of AVP. It comes from ancient ages where PMP were the next new thing.
Nowadays, it relies on Android MediaCodec and FFmpeg for demuxing and decoding.

Please see the entry point repo: https://github.com/archos-sa/aos-AVP

