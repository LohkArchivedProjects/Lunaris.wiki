# **Audio** ⇒ *Mixer*

### ⇨ About

*`Mixer` is a track manager, an interface to a `Voice` or other mixers. You should hook tracks to a mixer and the mixer mixes the tracks hooked.*

### ⇨ Interface

* [`create(const int, const ALLEGRO_AUDIO_DEPTH, const ALLEGRO_CHANNEL_CONF) : bool`](# "Create a mixer with a `frequency` (in hertz, defaults 48 kHz), `depth` (one of the enum, defaults to 16 bits) and `audio configuration` (mono, stereo, surround, defaults to stereo). Returns true on success.")
* [`destroy() : void`](# "Destroy the mixer (it should detach tracks attached to it, but it's recommended to detach manually)")
* [`attach_to(const mixer&) : bool`](# "A mixer can be attached to another mixer, creating sub-mixes. Good for a \"Master\" mixer and other options attached to it. This function makes THIS mixer \"slave\" of the one you're passing as argument. Returns true on success.")
* [`attach_to(const voice&) : bool`](# "Attach a mixer to an audio device (voice). Returns true on success.")
* [`get_gain() : float`](# "Get current mixer gain (1.0f is 100%).")
* [`set_gain(const float) : void`](# "Set mixer's gain (1.0f is 100%).")
* [`exists() : bool`](# "Check if this mixer is initialized. Recommended before any attach or get/set. Returns true if it's good.")

### ⇨ Examples

##### Simple one file music player (without error checks)
```cpp
Lunaris::voice audio;
audio.create();

Lunaris::mixer mixing;
mixing.create();
mixing.attach_to(audio);

Lunaris::track mytrack;
Lunaris::sample mysample;

mysample.load("fancy_music.ogg");

mytrack.load(mysample);
mytrack.attach_to(mixing);
mytrack.set_gain(0.3f);
mytrack.play();
```