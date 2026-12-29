# Interrupt and redirect a Go2 in MuJoCo

Start a right turn, interrupt it, then turn left from the heading the robot
actually reached. This standalone Python example connects AmphionLive-1.0
delegation to a local [Go2 simulator](https://github.com/syswonder/robot-unitree-go2-mujoco).
It has no hardware interface. Maintained by [@AlvieWang](https://github.com/AlvieWang).

![Go2 in a room between the Amphion Live voice panel and the MuJoCo controls](go2-web.webp)

*Web prototype shown idle, before the voice session connects.* Try “向右转”
(turn right), then “不对，改成向左转” (actually, turn left). The Python
example below demonstrates the correction using a scripted run or streamed
speech. The browser panels, microphone controls and room scene are separate
from this example.

## Run the physics example

Use Python 3.11 and Git. Run from this directory. The simulator checkout supplies
the robot, meshes, native controller and its bundled MoE Rough ONNX policy.
The client runs on CPU. Keep it separate from the speech server environment.

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
SIM="$PWD/.venv/go2-sim"
git init "$SIM"
git -C "$SIM" fetch --depth=1 https://github.com/syswonder/robot-unitree-go2-mujoco.git 6b6fd9af5f3e6293ff15eb5ca61b4df3730199d3
git -C "$SIM" checkout --detach FETCH_HEAD
python go2.py --sim-root "$SIM" --demo
```

Look for `script: right`, `script: pause`, `script: left`, then `reached`.
Each row includes x and y in metres and yaw in degrees. Add `--viewer`
on a graphical desktop to watch the run (use `mjpython` on macOS).
The headless path is enough to inspect the trajectory.

![Measured yaw during the scripted right turn, pause and left turn](heading.svg)

One headless `--demo` run with scripted inputs. The left turn started at
−46.2° and ended at +42.4°. The curve plots the base orientation in MuJoCo.
The timestamps measure elapsed time in the demo and say nothing about speech latency.

## Stream a voice command

1. On a GPU machine, follow the [serving quickstart](../../model_serving/README.md)
   through environment and checkpoint setup. From `model_serving/` in that
   environment, start a single-session server with built-in user captions enabled.

   ```bash
   python -m amphionlive1.server --checkpoint "$CKPT" --user-asr --no-idle-pause --port 8765
   ```

2. Wait for the listening message. If the server is remote, use the SSH tunnel
   described in the quickstart. Prepare your own mono 16 kHz PCM16 WAV.
   Try “向右转” (turn right), a short silence, then “不对，改成向左转”
   (change to a left turn). Start with about four seconds between phrases.
   The timing of the intervention depends on inference speed.

3. In the client shell from the previous section, run

   ```bash
   python go2.py --sim-root "$SIM" --wav command.wav --server ws://127.0.0.1:8765
   ```

The client sends 80 ms frames, including 0.8 s of leading silence and a 12 s
tail. It prints final captions, replies and motion events. It discards reply
audio. A spoken acknowledgement alone does not establish that a move ran.
Check for `right -> moving`, `pause -> paused`, `left -> moving` and
`reached` alongside the pose. Wait for the server to release the session
before starting another file.

## How the controller interprets speech

| Example utterance | Simulated effect |
| --- | --- |
| 向右转 / 向左转 | Set a relative 90° turn from the measured heading. |
| 再一点 | Set a 30° turn in the last turn direction from the current heading. |
| 前进 / 后退 | Walk 1 m forward or 0.5 m back along the starting heading. |
| 暂停 / 继续 | Hold at zero commanded velocity or resume the saved target. |
| 停下 | Request zero velocity and forget the target and turn direction. |

- A move requires a matching final `user.text` and a `delegate` task or
  interrupt within six seconds. A tool call received during a partial caption
  can wait for its final text. The example uses the server's own caption stream.
- Partial cues such as “停” and “不对” can pause a move before confirmation.
  A stop or cancellation can clear it independently. An unmatched correction
  can leave the robot paused. See [motion.py](motion.py) for the small vocabulary
  and caption spelling variants. Free-form distances and angles are unsupported.
- The loop advances physics in 2 ms steps against a monotonic clock. It aborts
  if physics falls over 500 ms behind. Each start or resume has a 12 s timeout.
  Completion uses a heading tolerance of 0.025 rad or a projected distance
  tolerance of 0.03 m. A stop requests zero velocity and the simulated body
  may still settle. The client exits when the audio tail ends even if a move
  is unfinished.

## Checks and dependencies

Run the routing and motion tests with only the Python standard library.

```bash
python -m unittest discover -s tests
```

Tested headlessly on Linux x86-64 with Python 3.11, the simulator commit above
and the versions in [requirements.txt](requirements.txt). Voice checks used
synthesized Mandarin WAVs and a running AmphionLive-1.0 server whose
[server.py](https://github.com/AmphionTeam/AmphionLive/blob/d98314c45a33204ba4e39a657af34abb2f644861/model_serving/amphionlive1/server.py)
matched the linked revision. The exact model weights are external. These checks
cover the simulated control path only. Live microphone input, the optional
viewer and physical robots were outside the test.
