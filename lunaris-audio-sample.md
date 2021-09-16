# **Audio** ⇒ *Sample*

### ⇨ About

*`Sample` is a "file" sample used for audio stuff in this library. To listen to a music, you need a `sample`, then you attach it to a `track`. The `track` will handle this `sample` data so you can listen to it.*

### ⇨ Interface

| Function | About |
|---|---|
| `load(const std::string&) : bool` | Loads a file with that path. If successful, returns true.
| `destroy() : void` | Destroy file sample. (Be sure no track is playing this sample before destroying it, or it'll be undefined behaviour)
| `exists() : bool` | Checks if something is loaded. True if yes.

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