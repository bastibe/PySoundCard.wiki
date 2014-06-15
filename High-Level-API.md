Status: open for discussion

PySoundCard is a wrapper for PortAudio and its API is more or less closely modeled after the PortAudio API.
This is really useful for implementing applications which need some kind of audio input/output.

It is, however, not quite practical if audio I/O is needed in an interactive Python session (e.g. using IPython).
In such a context it would be helpful to have a few simplified high-level commands which may cover only a subset of PortAudio's functionality, but which are much more concise and therefore easier to type.