# Static TDMA

Time Division Multiple Access (TDMA) lets nodes take turns sending data. Time is divided into repeating frames, and each frame contains equal-length slots. In static TDMA, each node uses the same assigned slot in every frame.

In this implementation, a frame has six slots of 0.1 seconds each. Five nodes send packets to a gateway. Each node uses its ID as its slot number.

| Slot   | 0      | 1      | 2      | 3      | 4      | 5    |
| ------ | ------ | ------ | ------ | ------ | ------ | ---- |
| Sender | Node 0 | Node 1 | Node 2 | Node 3 | Node 4 | Idle |

Each node sets its own timer. For example, node 2 sends its first packet at 0.2 seconds. One frame lasts 0.6 seconds, so its next two packets go out at 0.8 and 1.4 seconds.

The TPTP model counts time in ticks, with one tick per slot. If K = 0 denotes the first send, a node sends at tick node_id + 6 × K. The model uses this rule to check that distinct nodes never start sending at the same tick and that slot 5 stays idle in every frame.
