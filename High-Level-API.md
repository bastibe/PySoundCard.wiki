Status: open for discussion

This page was created because the discussion in [issue #19](https://github.com/bastibe/PySoundCard/issues/19#issuecomment-45372042) got too long.

PySoundCard is a wrapper for PortAudio and its API is more or less closely modeled after the PortAudio API.
This is really useful for implementing applications which need some kind of audio input/output.

It is, however, not quite practical if audio I/O is needed in an interactive Python session (e.g. using IPython).
In such a context it would be helpful to have a few simplified high-level commands which may cover only a subset of PortAudio's functionality, but which are much more concise and therefore easier to type.

## Possible Functionality

* play the contents of a given NumPy array
* record a given length of audio input into a NumPy array
* play and record at the same time (sample-accurately)
* query the currently available devices
* query current settings
* change settings for future calls
* en-queue an array for future playback
* play a sound while another is already playing

## Possible APIs

There are of course many ways to do this, we should try to find a good trade-off between simplicity (easy to understand, little amount of typing) and flexibility.

This is assumed in the following examples:

```python
import pysoundcard as pa
```

### A Single Stream, Global State

This is probably the easiest to use, but also has the most limitations.

```python
pa.play(myarray)
myrec = pa.rec(4.5)  # record 4.5 seconds of audio
myrec2 = pa.playrec(myarray)
```