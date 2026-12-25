---
title: Sound in Defold
brief: This manual explains how you bring sounds into your Defold project, play back and control them.
---

# Sound

Defold's sound implementation is simple but powerful. There are only two concepts that you need to be aware of:

Sound components
: These components contain an actual sound that should be played and are able to play back the sound.

Sound groups
: Each sound component can be designated to belong to a _group_. Groups offer an easy way to manage sounds that belong together in an intuitive way. For instance, a group `sound_fx` can be set up and any sound belonging to that group can be ducked by a simple function call.

## Creating a sound component

Sound components can only be instanced in-place in a game object. Create a new game object, right click on it and select <kbd>Add Component ▸ Sound</kbd> and press *OK*.

![Select component](images/sound/sound_add_component.jpg)

The created component has a set of properties that should be set:

![Select component](images/sound/sound_properties.png)

*Sound*
: Choose a sound file in _Wave_ (8-bit or 16-bit PCM), _Ogg Vorbis_ or _Ogg Opus_ format. To play Opus files, enable **Include Sound Decoder: Opus** in the [App Manifest](/manuals/app-manifest/#sound). If you trim the start of an Ogg Vorbis file without re-encoding it, the discarded samples may still play. Re-encode the file to preserve the trim.

*Looping*
: If checked the sound will play back in _Loopcount_ times or until explicitly stopped.

*Loopcount*
: The number of times a looping sound will play before stopping (0 means the sound should loop until explicitly stopped).

*Group*
: The name of the sound group the sound should belong to. If this property is left empty, the sound will be assigned to the built-in `master` group.

*Gain*
: You can set the gain for the sound directly on the component. This allows you to easily tweak the gain for a sound without going back to your sound program and performing a re-export. See below for details on how gain is calculated.

*Pan*
: You can set the pan value for the sound directly on the component. The pan must be a value between -1 (-45 degrees left) and 1 (45 degrees right).

*Speed*
: You can set the speed value for the sound directly on the component. A value of 1.0 is normal speed, 0.5 is half speed and 2.0 is double speed.


## Playing the sound

When you have a sound component set up properly, you can cause it to play its sound by calling [`sound.play()`](/ref/sound/#sound.play:url-[play_properties]-[complete_function]):

```lua
local play_id = sound.play("go#sound", {delay = 1, gain = 0.5, pan = -1.0, speed = 1.25})
```

Each playback uses a separate *voice*. `sound.play()` returns a numeric request ID (`play_id`). Save it to [control that voice](#controlling-individual-voices).

If Defold rejects a request because the audio device is unavailable or all voices are in use, `sound.play()` still returns a `play_id`, but the completion callback never runs. If you stop a delayed voice with `sound.stop()` before playback begins, the callback receives `hash("sound_stopped")` as its `message_id`.

::: sidenote
A sound will continue to play even if the game object the sound component belonged to is deleted. You can call [`sound.stop()`](/ref/sound/#sound.stop:url) to stop the sound (see below).
:::

### Controlling individual voices

[`sound.set_gain()`](/ref/sound/#sound.set_gain) and [`sound.set_pan()`](/ref/sound/#sound.set_pan) accept an optional third argument with a `play_id`. Use the ID returned by `sound.play()` and the URL of the same sound component:

```lua
function init(self)
    -- Save the ID of a voice that will start in one second.
    self.voice_id = sound.play("go#sound", { delay = 1 })
    -- Start another voice on the same component.
    sound.play("go#sound")

    -- Change only the delayed voice.
    sound.set_gain("go#sound", 0.4, { play_id = self.voice_id })
    sound.set_pan("go#sound", -0.5, { play_id = self.voice_id })
end
```

These targeted calls leave other voices and the component's gain and pan defaults unchanged. They work for delayed and paused voices, so the new values apply when the voice starts or resumes. An unknown ID or an ID whose playback has finished has no effect.

Omit `play_id` to update all voices and the component defaults used for future playback:

```lua
sound.set_gain("go#sound", 0.8)
sound.set_pan("go#sound", 0.0)
```

Passing `{ play_id = nil }` also omits the ID. If you clear a saved ID when playback ends, check that it is not `nil` before using it for a targeted update.

## Stopping the sound

If you wish to stop playing a sound you can call [`sound.stop()`](/ref/sound/#sound.stop:url):

```lua
sound.stop("go#sound")
```

## Gain

![Gain](images/sound/sound_gain.png)

The sound system has 4 levels of gain:

- The gain set on the sound component.
- The gain set when starting the sound via a call to `sound.play()` or when changing the gain on [one or all voices](#controlling-individual-voices) via a call to `sound.set_gain()`.
- The gain set on the group via a [`sound.set_group_gain()`](/ref/sound#sound.set_group_gain) function call.
- The gain set on the `master` group. This can be altered with `sound.set_group_gain(hash("master"), gain)`.

When **Use Linear Gain** is enabled in the [Sound project settings](/manuals/project-settings/#sound) (the default), the output gain is the result of these four gains multiplied. A gain of `1.0` is unity gain (0 dB). When linear gain is disabled, Defold applies a nonlinear curve during mixing, so the direct four-way multiplication and decibel conversion below do not describe the resulting output level.

## Sound groups

Any sound component with a sound group name specified will be put in a sound group with that name. If you don't specify a group the sound will be assigned to the `master` group. You can also explicitly set the group on a sound component to `master` which has the same effect.

A few functions are available to get all available groups, get the string name, get and set gain, rms (see http://en.wikipedia.org/wiki/Root_mean_square) and peak gain. There is also a function that allows you to test if the target device's music player is running:

```lua
-- If sound playing on this iPhone/Android device, silence everything
if sound.is_music_playing() then
    for i, group_hash in ipairs(sound.get_groups()) do
        sound.set_group_gain(group_hash, 0)
    end
end
```

The groups are identified with a hash value. The string name can be retrieved with [`sound.get_group_name()`](/ref/sound#sound.get_group_name) which can be used to display group names in development tools, for instance a mixer to test group levels.

![Sound group mixer](images/sound/sound_mixer.png)

::: important
You should not write code that relies on the string value of a sound group since they are not available in release builds.
:::

With **Use Linear Gain** enabled, convert a positive gain value to decibels with the standard formula:

```math
db = 20 \times \log \left( gain \right)
```

```lua
for i, group_hash in ipairs(sound.get_groups()) do
    -- The name string is only available in debug. Returns "unknown_*" in release.
    local name = sound.get_group_name(group_hash)
    local gain = sound.get_group_gain(group_hash)

    -- Convert to decibel.
    local db = 20 * math.log10(gain)

    -- Get RMS (gain Root Mean Square). Left and right channel separately.
    local left_rms, right_rms = sound.get_rms(group_hash, 2048 / 65536.0)
    left_rmsdb = 20 * math.log10(left_rms)
    right_rmsdb = 20 * math.log10(right_rms)

    -- Get gain peak. Left and right separately.
    left_peak, right_peak = sound.get_peak(group_hash, 2048 * 10 / 65536.0)
    left_peakdb = 20 * math.log10(left_peak)
    right_peakdb = 20 * math.log10(right_peak)
end

-- Set the master gain to +6 dB (math.pow(10, 6/20)).
sound.set_group_gain("master", 1.995)
```

Defold 1.10.2 corrected a long-standing attenuation of roughly 3 dB in the sound mixer. If an older project's mix compensated for that attenuation and sounds louder after upgrading, retune the global **Sound ▸ Gain** setting or the affected group gains.

## Gating sounds

If your game plays the same sound on an event and that event is triggered often, you run the risk of playing the same sound two times or more almost at the same time. If that happens, the sounds will be _phase shifted_ which can result in some very noticeable artifacts.

![Phase shift](images/sound/sound_phase_shift.png)

The easiest way to deal with this problem is to build a gate that filters sound messages and does not allow the same sound to be played more than once within a set interval:

```lua
-- Don't allow the same sound to be played within "gate_time" interval.
local gate_time = 0.3

function init(self)
    -- Store played sound timers in a table and count down each frame until they have been
    -- in the table for "gate_time" seconds. Then remove them.
    self.sounds = {}
end

function update(self, dt)
    -- Count down the stored timers
    for k,_ in pairs(self.sounds) do
        self.sounds[k] = self.sounds[k] - dt
        if self.sounds[k] < 0 then
            self.sounds[k] = nil
        end
    end
end

function on_message(self, message_id, message, sender)
    if message_id == hash("play_gated_sound") then
        -- Only play sounds that are not currently in the gating table.
        if self.sounds[message.soundcomponent] == nil then
            -- Store sound timer in table
            self.sounds[message.soundcomponent] = gate_time
            -- Play the sound
            sound.play(message.soundcomponent, { gain = message.gain })
        else
            -- An attempt to play a sound was gated
            print("gated " .. message.soundcomponent)
        end
    end
end
```

To use the gate, simply send it a `play_gated_sound` message and specify the target sound component and sound gain. The gate will call `sound.play()` with the target sound component if the gate is open:

```lua
msg.post("/sound_gate#script", "play_gated_sound", { soundcomponent = "/sounds#explosion1", gain = 1.0 })
```

::: important
It does not work to have the gate listen to `play_sound` messages since that name is reserved by the Defold engine. You will get unexpected behavior if you use reserved message names.
:::


## Runtime manipulation
You can manipulate sounds in runtime through a number of different properties (refer to the [API docs for usage](/ref/sound/)). The following properties can be manipulated using `go.get()` and `go.set()`:

`gain`
: The gain for the sound component (`number`).

`pan`
: The pan for the sound component (`number`). The pan must be a value between -1 (-45 degrees left) and 1 (45 degrees right).

`speed`
: The speed for the sound component (`number`). A value of 1.0 is normal speed, 0.5 is half speed and 2.0 is double speed.

`sound`
: The resource path to the sound (`hash`). You can use the resource path to change the sound using `resource.set_sound(path, buffer)`. Example:

```lua
local boom = sys.load_resource("/sounds/boom.wav")
local path = go.get("#sound", "sound")
resource.set_sound(path, boom)
```


## Project configuration

The *game.project* file has a few [project settings](/manuals/project-settings#sound) related to sound components.

## Sound Streaming

It is also possible to support [streaming sounds](/manuals/sound-streaming)
