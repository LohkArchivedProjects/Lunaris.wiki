# **Audio** ⇒ *Track*

### ⇨ About

*`Track` is the one that controls a file sample. You use this with a `Sample` to play a music file.*

### ⇨ Interface

| Function | About |
|---|---|
| `load(const sample&) : bool` | Set a sample and loads. Return true if success. |
| `destroy() : void` | Destroy this track, if exists. |
| `attach_to(const mixer&) : bool` | Attach this track to a mixer. Return true if success. |
| `play() : void` | Play or resume. |
| `pause() : void` | Pause and save point. |
| `stop(): void` | Stop and reset to begin of the sample. |
| `is_playing(): bool` | Get if file is currently playing. |
| `get_channel_configuration() : ALLEGRO_CHANNEL_CONF` | Get channel configuration of the file. |
| `get_channels_num() : size_t` | How many channels does this track have? |
| `get_depth() : ALLEGRO_AUDIO_DEPTH` | What is the depth/resolution of this file? |
| `get_depth_bits() : int` | What is the depth/resolution of this file? (already translated to bits. 0 if failed) |
| `get_frequency() : unsigned` | Get track's frequency. (Hertz) |
| `get_length_samples() : unsigned` | Get how many samples a track has. |
| `set_length_samples(const unsigned) : void` | Force a length in samples. |
| `get_length_ms() : size_t` | Get length in milliseconds instead of samples. |
| `set_length_ms(const size_t) : void` | Force a length in milliseconds. |
| `get_position_samples() : unsigned` | Get current position in samples. |
| `set_position_samples(const unsigned) : void` | Set position in samples. |
| `get_position_ms() : size_t` | Get current position in milliseconds. |
| `set_position_ms(const size_t) : void` | Set position in milliseconds. |
| `get_speed() : float` | Get current speed (`1.0f` = 1x). |
| `set_speed(const float) : void` | Set speed (`1.0f` = 1x). |
| `get_gain() : float` | Get track gain (`1.0f` = 100%). |
| `set_gain(const float) : void` | Set track gain (`1.0f` = 100%). |
| `get_pan() : float` | Get current balance/pan (stereo) [-1.0f, 1.0f] (negative goes to left, special possible case: -1000.0f = DEFAULT). |
| `set_pan(const float) : void` | Set balance/pan (stereo) [-1.0f, 1.0f] (use ALLEGRO_AUDIO_PAN_NONE to reset to default). |
| `get_time_s() : float` | Get full track size in seconds. |
| `get_play_mode() : ALLEGRO_PLAYMODE` | Get current play mode. |
| `set_play_mode(const ALLEGRO_PLAYMODE) : void` | Set a play mode. |

### ⇨ Examples

**1. Simple one file music player (without error checks)**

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

**2. Advanced one file music player (without error checks)**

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

Lunaris::cout << "Loaded fancy music. Detailed info:";
Lunaris::cout << "Channels: " << mytrack.get_channels_num();
Lunaris::cout << "Bit depth: " << mytrack.get_depth_bits();
Lunaris::cout << "Frequency: " << static_cast<int>(mytrack.get_frequency() / 1000) << (mytrack.get_frequency() % 1000 != 0 ? ("." + std::to_string((mytrack.get_frequency() / 100) % 10)) : "") << " kHz";
Lunaris::cout << "Length: " << mytrack.get_time_s() << " second(s)";
Lunaris::cout << "Starting track...";

mytrack.play();

while (mytrack.is_playing()) {
	Lunaris::cout << "[" << static_cast<int>(mytrack.get_position_ms() * 0.001f) << " of " << mytrack.get_time_s() << " sec]";
	std::this_thread::sleep_for(std::chrono::seconds(1));
}

Lunaris::cout << "Ended playing track!";
```

*possible output for #2:*

![Console output](https://media.discordapp.net/attachments/887891908129595442/887891926949449788/unknown.png)