# Sound effect API

Header: ``centurion/audio/sound_effect.hpp``

The sound effect API is dependent on the SDL_mixer extension library.

The music and sound effect APIs are quite similar. However, unlike music, several sound effects can be played simultaneously.

## Synopsis

### `BasicSoundEffect` (Class)

This class has an owner and handle version, `SoundEffect` and `SoundEffectHandle`,respectively.

Supported audio file formats include:

- `.wav`
- `.aiff`
- `.voc`
- `.ogg`
- `.voc`

Since 3.0.0.
