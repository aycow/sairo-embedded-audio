# Digital round-trip test

[Back to Sairo](../README.md)

With the output muted, I sent a digital marker through the Daisy and CM5 audio path and counted the frames until it returned. Both tests ran at 96 kHz.

| Hardware test | Frames | Digital round trip |
|---|---:|---:|
| First | 304 | 3.167 ms |
| Second | 320 | 3.333 ms |

The first result rounds to **3.2 ms**. The marker returned one 16-frame block later in the second test. These two observations do not establish a worst-case bound or measure analog input-to-output latency.

The [bench clip](../media/bench.mp4) shows the touchscreen editor in use. The bench photo shows a physical prototype. The Rev B board and enclosure views are renders. Full qualification of the assembled carrier remains open.
