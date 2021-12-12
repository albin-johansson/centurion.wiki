# Music API

Header: ``centurion/audio/music.hpp``

The music API is dependent on the SDL_mixer extension library.

## Synopsis

### `MusicType` (Enum)

Represents the various supported music types.

See `Mix_MusicType`.

Since 3.0.0.

---

### `FadeStatus` (Enum)

Represents different playback fade states.

See `Mix_Fading`.

Since 3.0.0.

---

### `Music` (Class)

Represents a music file.

Note, only one music instance can ever be playing at a time, which means that many of
the functions of the `Music` class are static.

Supported audio formats include:

- `.wav`
- `.aiff`
- `.voc`
- `.mod`
- `.mid`
- `.ogg`
- `.mp3`
- `.flac`

See `Mix_Music`

Since 3.0.0.

### Usage

```C++
  cen::Music music{"foo.mp3"};

  /* Play the music once */
  music.Play();

  /* Pause the currently playing music */
  cen::Music::Pause();

  /* Resume playback of paused music */
  cen::Music::Resume();

  /* Stops all currently playing or fading music */
  cen::Music::Halt();

  /* Play music and gradually increase volume over 500 milliseconds */
  music.FadeIn(cen::Music::Ms{500});

  /* Fade out the currently playing music */
  cen::Music::FadeOut(cen::Music::Ms{123});

  if (cen::Music::IsFading()) {
    /* Music is currently fading in/out */
  }
  
  if (cen::Music::IsPlaying()) {
    /* Music is currently playing */
  }
```
