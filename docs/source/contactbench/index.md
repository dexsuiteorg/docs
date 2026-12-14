---
myst:
  html_meta:
    description: "ContactBench in DexSuite: the 50 printed objects of the ContactBench 1.0 kit as Genesis assets and its 36 tasks as environments, every variant in the name, every mechanism's forces checked."
---

# ContactBench

<span class="ds-chip blue">objects</span><span class="ds-chip blue">tasks</span><span class="ds-chip">branch contactbench</span>

<p class="ds-lede">The printable kit of ContactBench 1.0 and its 36 tasks, in DexSuite for Genesis 0.4.3. The 50
3D-printed objects keep the springs, locks, plugs and threads measured on the printed parts; each task keeps
ContactBench's variations in its name and its success criterion, and comes with a scripted expert that works
through contact. The experts solve every final episode of 31 tasks and most of three more; the keyring task (C02)
and the door opened with a key from the keychain (C03) are not solved yet.</p>

<figure><video class="ds-video" src="../_static/clips/contactbench.mp4" poster="../_static/clips/contactbench.jpg" muted loop playsinline preload="none"></video><figcaption>Scripted experts on the Franka with the UMI gripper. Every clip is a physics rollout in Genesis, shown with the readings of the gripper's two tactile pads and the force at the wrist.</figcaption></figure>

:::{note}
ContactBench is on the `contactbench` branch of DexSuite, not yet in a release or in the pip package:
`git clone -b contactbench https://github.com/anashoussaini/Dexsuite.git`, then `pip install -e .` in the clone.
:::

## At a glance

<dl class="ds-spec">
<dt>Source</dt><dd><a href="https://jingyi-xiang.github.io/contactbench/">ContactBench 1.0</a> (Xiang, Wang, Bohg, Yuan; arXiv:2610.24512), from <a href="https://github.com/Michaelwyx/contactbench-sim">contactbench-sim</a> (MIT)</dd>
<dt>Tasks</dt><dd>36: the website's 31 tasks and its 5 long-horizon tasks (C01-C05), 369 variants</dd>
<dt>Robot</dt><dd>Franka with the UMI gripper, whose two fingertip pads are tactile</dd>
<dt>Objects</dt><dd>50: 30 free parts, 8 fixed parts, 3 bottles (bottle and cap), 9 mechanisms</dd>
<dt>Object variants</dt><dd>242, plus the door's 123 configurations and 66 threaded pairs installed on their static part</dd>
<dt>Simulator</dt><dd>Genesis 0.4.3, dt 2 ms</dd>
<dt>Code</dt><dd>tasks in <code>dexsuite/environments/single/contactbench/</code>, experts in <code>scripts/contactbench/experts/</code>, objects in <code>dexsuite/utils/contactbench.py</code></dd>
<dt>Files</dt><dd><code>dexsuite/models/objects/contactbench/</code>, one MJCF per variant and a <code>manifest.json</code> with every value and where it comes from</dd>
</dl>

<figure><a href="../_static/contactbench/kit.webp"><img class="ds-render" src="../_static/contactbench/kit.webp" alt="49 of the 50 ContactBench objects in DexSuite, the default variant of each, rendered in Genesis"></a><figcaption>The default variant of 49 of the 50 objects, rendered in Genesis; charging block 5, built from the website's STL, is not in the image. Open the image for the names and sizes.</figcaption></figure>

## Tasks

Every task is an environment named `cb_<task>`, with its variant in the name: one token per variation, joined by
`-`, in any order, the default for any variation left out. An unknown token fails before Genesis starts.

```python
import dexsuite as ds

env = ds.make("cb_turn_door_handle-handle2-s10-u72", manipulator="franka", gripper="umi")
obs, info = env.reset(seed=0)
env.task_name                  # "cb_turn_door_handle-handle2-s10-u72"
# after each step:
info["success"]                # every check of ContactBench's criterion passed
info["criteria"]               # each check by name, e.g. "unlocked_by_handle_then_opened"
info["progress"]               # the share of the task's stages reached
info["peak_wrist_force_N"]     # the episode's peak wrist force (10 ms mean); the paper counts peaks over 40 N
info["sim_unstable"]           # the simulation blew up in this env: its episode ends as a failure
```

Each task splits ContactBench's success criterion into named checks computed from the simulated state, and
randomizes its start like ContactBench, within the paper's 0.15 m square where the paper gives one. Each has a
scripted expert that drives it through the ordinary action interface and closes the loop on measured state: it never
sets the scene's state, and nothing is welded. One episode per seed:

```bash
python scripts/contactbench/experts/turn_door_handle.py handle2 s10 u72 --seed 0
```

The expert's verdict (success, every check, progress and the peak wrist force) goes to
`outputs/contactbench/experts/`. The table gives each expert's results over every variant: the episodes it solved
with the peak wrist force under 40 N, on seeds 0-2, which it was tuned on, and on held-out seeds (1000 and up), and
the highest peak wrist force over all of them. The experts were developed on seeds below 1000; where a held-out
failure led to a fix, the fix was built from the kind of failure, and fresh held-out seeds (2000 and up) were added
after it.

| Web | Task | Environment | Variants | Seeds 0-2 | Held-out seeds | Peak wrist force |
|---|---|---|---|---|---|---|
| 01 | Grasp target key from keychain | `cb_grasp_target_key_from_keychain` | 6 | 18/18 | 48/48 | 10 N |
| 02 | Retrieve single utensil from bin | `cb_retrieve_single_utensil_from_bin` | 28 | 68/84 | 68/84 | 32 N |
| 03 | Retrieve single fastener from bin | `cb_retrieve_single_fastener_from_bin` | 14 | 31/42 | 27/42 | 25 N |
| 04 | Retrieve top cup from stack | `cb_retrieve_top_cup_from_stack` | 3 | 9/9 | 30/30 | 4 N |
| 05 | Retrieve single card from deck | `cb_retrieve_single_card_from_deck` | 3 | 9/9 | 30/30 | 7 N |
| 06 | Pick up object from platform | `cb_pick_up_object_from_platform` | 5 | 15/15 | 30/30 | 21 N |
| 07 | Collect utensils | `cb_collect_utensils` | 10 | 30/30 | 30/30 | 16 N |
| 08 | Collect fasteners | `cb_collect_fasteners` | 16 | 48/48 | 57/57 | 1 N |
| 09 | Hang object | `cb_hang_object` | 3 | 9/9 | 33/33 | under 1 N |
| 10 | Place utensil into bin | `cb_place_utensil_into_bin` | 12 | 36/36 | 36/36 | 2 N |
| 11 | In-hand repose | `cb_in_hand_repose` | 3 | 9/9 | 30/30 | 2 N |
| 12 | In-hand grasp transition | `cb_in_hand_grasp_transition` | 3 | 9/9 | 30/30 | 4 N |
| 13 | Tighten screw with Allen key | `cb_tighten_screw_with_allen_key` | 2 | 6/6 | 30/30 | 5 N |
| 14 | Loosen screw with Allen key | `cb_loosen_screw_with_allen_key` | 1 | 3/3 | 30/30 | 4 N |
| 15 | Tighten screw with screwdriver | `cb_tighten_screw_with_screwdriver` | 2 | 6/6 | 30/30 | 5 N |
| 16 | Loosen screw with screwdriver | `cb_loosen_screw_with_screwdriver` | 1 | 3/3 | 30/30 | 5 N |
| 17 | Tighten nut with wrench | `cb_tighten_nut_with_wrench` | 4 | 12/12 | 32/32 | 4 N |
| 18 | Loosen nut with wrench | `cb_loosen_nut_with_wrench` | 1 | 3/3 | 30/30 | under 1 N |
| 19 | Put bottle cap onto bottle | `cb_put_bottle_cap_onto_bottle` | 15 | 45/45 | 45/45 | 17 N |
| 21 | Thread nut onto screw | `cb_thread_nut_onto_screw` | 1 | 3/3 | 60/60 | 15 N |
| 22 | Insert key into lock | `cb_insert_key` | 1 | 3/3 | 33/33 | 16 N |
| 23 | Plug in charger | `cb_plug_in_charger` | 20 | 60/60 | 126/126 | 39 N |
| 24 | Place card into holder | `cb_place_card_into_holder` | 3 | 9/9 | 39/39 | under 1 N |
| 25 | Stack cups | `cb_stack_cups` | 3 | 9/9 | 30/30 | 9 N |
| 26 | Plug in Ethernet | `cb_plug_in_ethernet` | 1 | 3/3 | 60/60 | 18 N |
| 27 | Plug in USB | `cb_plug_in_usb` | 12 | 36/36 | 36/36 | 35 N |
| 28 | Turn key to unlock door | `cb_turn_key` | 4 | 12/12 | 44/44 | 11 N |
| 29 | Turn doorknob to open door | `cb_turn_doorknob` | 90 | 270/270 | 270/270 | 8 N |
| 30 | Turn door handle to open door | `cb_turn_door_handle` | 30 | 90/90 | 90/90 | 27 N |
| 31 | Turn dial to target position | `cb_turn_dial_to_target_position` | 22 | 66/66 | 96/96 | 37 N |
| 32 | Install light bulb | `cb_install_light_bulb` | 45 | 135/135 | 295/295 | 21 N |
| C01 | Assemble toy block | `cb_assemble_toy_block` | 1 | 3/3 | 41/42 | 13 N |
| C02 | Add keys to keyring | `cb_add_keys_to_keyring` | 1 | 0/3 | 0/36 | 19 N |
| C03 | Unlock and open door | `cb_unlock_and_open_door` | 1 | 0/3 | 0/3 | 13 N |
| C04 | Sort utensils | `cb_sort_utensils` | 1 | 3/3 | 36/36 | 24 N |
| C05 | Sort fasteners | `cb_sort_fasteners` | 1 | 3/3 | 33/33 | 16 N |

Two long-horizon experts do not finish their task yet. C02's puts the first key onto the ring in 7 of its 39
episodes and a second key in one of them; C03's stops while it separates the door key from the keychain or takes it
up again for the lock. Both stop by themselves, under the force limit and with no arm link touching anything. 02 and
03 end at the paper's 60 s, and their experts fail where no pinch on the target fits the bin or holds. The notes on
the branch (`docs/contactbench_tasks/`) give each expert's stages and where its episodes stop.

**Variations.** The tokens of each task, its default first; the objects' tokens are the kit's
([Names](#names)), the rest are words.

```{list-table}
:header-rows: 1
:widths: 34 56 10
:class: ds-catalog

* - Environment
  - Variations and their tokens (default first)
  - Variants
* - `cb_grasp_target_key_from_keychain`
  - Object geometry: `key1` `key2` `key3` `fob`<br>Number of objects: `n4` `n2`
  - 6
* - `cb_retrieve_single_utensil_from_bin`
  - Scene arrangement: `horizontal` `vertical` `mixed`<br>Object type (target): `chopstick` `fork` `knife` `spoon`<br>Number of objects: `n12` `n14` `n20`
  - 28
* - `cb_retrieve_single_fastener_from_bin`
  - Object geometry: `l6p5` `l7p5` `l7` `l8` `l9` `llong` `nut`<br>Number of objects: `n12` `n9`
  - 14
* - `cb_retrieve_top_cup_from_stack`
  - Number of objects: `n3` `n2` `n5`
  - 3
* - `cb_retrieve_single_card_from_deck`
  - Number of objects: `n4` `n2` `n6`
  - 3
* - `cb_pick_up_object_from_platform`
  - Object type: `card` `ruler` `key1` `nut` `allenkey`
  - 5
* - `cb_collect_utensils`
  - Object geometry: `mixed` `chopstick` `fork` `knife` `spoon`<br>Number of objects: `n6` `n3`
  - 10
* - `cb_collect_fasteners`
  - Object geometry: `nut` `mixed` `l6p5` `l7p5` `l7` `l8` `l9` `llong`<br>Number of objects: `n8` `n4`
  - 16
* - `cb_hang_object`
  - Object type: `wrench` `keychain` `ruler`
  - 3
* - `cb_place_utensil_into_bin`
  - Object geometry: `fork` `chopstick` `knife` `spoon`<br>Scene arrangement: `mixed` `vertical` `horizontal`
  - 12
* - `cb_in_hand_repose`
  - Object type: `key1` `usb` `screw`
  - 3
* - `cb_in_hand_grasp_transition`
  - Object type: `allen` `screwdriver` `wrench`
  - 3
* - `cb_tighten_screw_with_allen_key`
  - Required rotation amount: `l6p5` `l7p5`
  - 2
* - `cb_tighten_screw_with_screwdriver`
  - Required rotation amount: `l6p5` `l7p5`
  - 2
* - `cb_tighten_nut_with_wrench`
  - Required rotation amount: `l7` `l8` `l9` `llong`
  - 4
* - `cb_put_bottle_cap_onto_bottle`
  - Object geometry: `bottle1` `bottle2` `bottle3`<br>Amount of rotation to tighten: `t2` `t2p5` `t3` `t3p5` `t4`
  - 15
* - `cb_plug_in_charger`
  - Insertion force: `f0p4` `f0p7` `f0p85` `f1`<br>Object geometry: `block1` `block2` `block3` `block4` `block5`
  - 20
* - `cb_place_card_into_holder`
  - Number of objects: `n3` `n1` `n2`
  - 3
* - `cb_stack_cups`
  - Number of objects: `n3` `n2` `n5`
  - 3
* - `cb_plug_in_usb`
  - Insertion force: `f0p2` `f0p4` `f0p6`<br>Object geometry: `stick1` `stick2` `stick3` `stick4`
  - 12
* - `cb_turn_key`
  - Required rotation amount: `u90` `u180` `u270` `u360`
  - 4
* - `cb_turn_doorknob`
  - Doorknob geometry: `knob1d55` `knob1d50` `knob1d60` `knob2d50` `knob2d55` `knob2d60`<br>Rotation force: `s5` `s7p5` `s10`<br>Amount of rotation to unlock: `u60` `u40` `u48` `u72` `u80`
  - 90
* - `cb_turn_door_handle`
  - Door handle geometry: `handle1` `handle2`<br>Rotation force: `s5` `s7p5` `s10`<br>Amount of rotation to unlock: `u60` `u40` `u48` `u72` `u80`
  - 30
* - `cb_turn_dial_to_target_position`
  - Object type: `push` `standard` `snap`<br>Object geometry: `flat` `round`<br>Target position: `to90` `to45` `to60` `to120` `to135` `to180`
  - 22
* - `cb_install_light_bulb`
  - Object geometry: `bulb1` `bulb2` `bulb3`<br>Lightbulb geometry: `d55` `d45` `d50` `d60` `d65` `d70` `d80` `d90`<br>Amount of rotation to tighten: `t2` `t2p5` `t3` `t3p5` `t4`
  - 45
```

Without variations: `cb_loosen_screw_with_allen_key`, `cb_loosen_screw_with_screwdriver`, `cb_loosen_nut_with_wrench`, `cb_thread_nut_onto_screw`, `cb_insert_key`, `cb_plug_in_ethernet`, `cb_assemble_toy_block`, `cb_add_keys_to_keyring`, `cb_unlock_and_open_door`, `cb_sort_utensils`, `cb_sort_fasteners`.

### Where the tasks differ from ContactBench

* **Robot.** The Franka with the UMI gripper and DexSuite's IK. The paper's robot is a UR5e with a WSG50
  parallel-jaw gripper (GelSight Mini tactile fingers on four tasks, Fin-Ray fingers on two); ContactBench's
  simulation uses its own arm and gripper rig.
* **Gripper pads.** The UMI's elastomer pads get a 10 ms contact time constant, friction 1.4 and torsional friction
  of 5 mm, as ContactBench's condim 4. Genesis's no-slip pass stands in for MuJoCo's impratio 10.
* **Wrist force.** The paper counts the episodes whose peak wrist force exceeds 40 N. Here the peak is taken on the
  gripper's net contact force averaged over 10 ms, about what a wrist force/torque sensor at 100 Hz reads; the raw
  per-step peak is recorded too. No final episode's 10 ms peak reaches 40 N (the highest is 39.2 N, plugging in a
  charger). A single physics step reads more in 117 of the 3,143 final episodes: on the dials (71, up to 179 N as a
  snap dial's detent lets go), the charger (24) and the USB stick (21), and in one utensil pull.
* **Thread starts.** In the cap, bulb and nut tasks a free part that sits on its thread start is switched onto the
  kit's thread joint ([How the physics is checked](#how-the-physics-is-checked)).
* **Friction is a pyramid, not a cone.** Genesis 0.4.3 gives each contact four friction edges along two tangents;
  there is no elliptic cone and no impratio (ContactBench's rig uses an elliptic cone). On a floor the tangents are
  the world x and y axes, whatever the part's yaw. A 7.4 g fork dragged at 2-20 mm/s over a bin floor (μ 0.5) slides
  at 0.49-0.53 of its weight along an axis and at 0.34-0.39 (about μ/√2) along the diagonal, and is pushed sideways
  by up to 0.14 of its weight.
* **Parts at rest creep.** Parts lying on a floor and on each other never come fully to rest: 20 s after the start,
  with nothing touching them, a bin's parts still move 0.01-0.38 mm per 0.5 s and the piles slump. Higher friction,
  stiffer or more damped contacts and the no-slip pass were tried; none removed it without other harm. So the
  tasks hand over their starts only once they have settled (each task's notes say how).
* **Tasks ContactBench does not simulate.** Inserting the key (22), the two in-hand tasks (11, 12) and the five
  long-horizon tasks take their starts, checks and thresholds from the paper's text.
* **Task by task.** The larger departures (each family's notes on the branch give the rest):
  * 02 and 03 stop at the paper's 60 s. In 03, and for a fork, knife or spoon in 02's horizontal bin, one copy of
    the target is lowered into the bin last (the paper: it "is placed in the bin alongside multiple other" parts);
    lowered in at random, it can end up where no pinch fits the bin.
  * The bin tasks' parts that the robot has not touched for 0.2 s have contact damping ratio 3 instead of 1, so
    that the piles keep still; the robot always meets the parts as built.
  * 21: the nut's slide is damped at 50 N s/m in place of the kit's 100 g armature, against the bare nut's jumps on
    its helix.
  * 28: the key is a free body that turns the plug through contact (ContactBench welds it into the plug).
  * C02: the split ring stands in a fixed holder of three sprung jaws, tilted 45 deg up. In the paper the ring lies
    loose among the keys, and one parallel gripper cannot open a split ring on the table. C02 runs at Genesis's
    64-bit precision only, which is fixed per process: make it with `sim=SimOptions(precision="64")`
    (`dexsuite.options.SimOptions`) in a process whose Genesis has not started yet.
  * C03: the free keychain parts' spin is limited to 100 rad/s.
  * The paper times none of the long-horizon tasks; their horizons come from the experts' times: C01 637.8 s,
    C02 762 s, C03 420 s, C04 331 s, C05 193.8 s.

Each task's start state, checks, expert and differences are written out on the `contactbench` branch, in
`docs/contactbench_tasks/`.

## Names

Every object has a **slug**: its ContactBench name with `-` replaced by `_` (`doorknob_module`, `bottle_1`). Every
variant has a **variant slug**: one **token** per variation, joined by `-`, in the object's order
(`s10-u72-handle2`). A token is a letter and a value, with `.` written as `p`. An object without variants has the
empty variant slug.

| Letter | Variation (ContactBench's name) | Value | Example | Objects |
|---|---|---|---|---|
| `f` | Insertion force | indent of the printed spring, mm | `f0p85`: 0.85 mm | `outlet`, `usb_slot` |
| `s` | Rotation force | length of the printed return spring, mm | `s7p5`: 7.5 mm | `doorknob_module` |
| `u` | Amount of rotation to unlock | degrees | `u72` | `doorknob_module`, `lock_module` |
| `t` | Amount of rotation to tighten | revolutions | `t2p5`: 2.5 revolutions | `bottle_1` to `bottle_3`, the light bulbs, `lightbulb_slot` |
| `d` | Lightbulb geometry | diameter, mm | `d60` | `lightbulb_1` to `lightbulb_3` |
| `l` | Screw length, bolt length | revolutions of thread, or `long` | `l7p5`, `llong` | `screw`, `bolt` |

Two variations are words instead of a letter:
* **the doorknob module's grip:** `handle1`, `handle2`, or a knob, `knob1d50` ... `knob2d60` (knob 1 or 2 and its
  diameter);
* **a dial's knob:** `flat` or `round`.

A partial slug takes the default for every variation it leaves out, and tokens can come in any order:

```python
from dexsuite.utils import contactbench as cb

v = cb.variant("doorknob_module", "s10-u72-handle2")
v.params["K_Nm_per_rad"], v.params["stop_deg"]   # 0.78, 70.8
cb.variant("doorknob_module", "u72").name        # "s5-u72-handle1": defaults
```

Files follow the names:
* `<object>/<variant>.xml`, or `<object>/<object>.xml` for an object without variants;
* `<object>/<variant>.<part>.xml` for the parts of a bottle (`bottle_1/t2p5.cap.xml`);
* `<static part>/<variant>.installed[-<moving part>-<its variant>].xml` for a threaded pair
  (`lightbulb_slot/t2.installed-lightbulb_1-d55.xml`);
* `door/<doorknob variant>-<lock variant>.xml` for the door, which carries both modules on its leaf
  (`door/s7p5-u72-handle2-u90.xml`).

Task environments carry their variant in the name the same way: `cb_<task>-<tokens>` (see [Tasks](#tasks)).

## Load an object

```python
import genesis as gs
from dexsuite.utils import contactbench as cb

v = cb.variant("doorknob_module", "s10-u72-handle2")
module = scene.add_entity(cb.morph(v, pos=(0.5, 0.0, 0.0)))  # gs.morphs.MJCF
scene.build()
cb.apply_dof_forces(module, v)   # the return spring's preload
cb.stiffen(robot_entity)         # the fingers get the kit's contacts
```

A threaded pair comes installed: the static part fixed, the moving part seated on a joint that turns it along the
thread. Its friction depends on the load and is set every step:

```python
p = cb.installed("bottle_1", "t2p5")
# a variant with several pairs names one:
# cb.installed("lightbulb_slot", "t2", "lightbulb_1-d55")
ent = scene.add_entity(cb.morph(p, pos=(0.5, 0.0, 0.0)))
scene.build()
hook = cb.ThreadFriction(scene, ent, p)
cb.set_turns(ent, p, 1.0)                # one turn off the seat
hook.pre_step(); scene.step(); hook.post_step()
hook.seated, hook.disengaged
```

## Catalog

**Objects with variants**, each variation on its own line:

```{list-table}
:header-rows: 1
:widths: 24 48 18 10
:class: ds-catalog

* - Object
  - Variations and their tokens
  - Default
  - Variants
* - `bolt`<br>free part
  - Bolt length: `l7` `l8` `l9` `llong`
  - `l7`
  - 4 + 3 installed pairs
* - `bottle_1`<br>bottle and cap
  - Amount of rotation to tighten: `t2` `t2p5` `t3` `t3p5` `t4`
  - `t2`
  - 5 + 5 installed pairs
* - `bottle_2`<br>bottle and cap
  - Amount of rotation to tighten: `t2` `t2p5` `t3` `t3p5` `t4`
  - `t2`
  - 5 + 5 installed pairs
* - `bottle_3`<br>bottle and cap
  - Amount of rotation to tighten: `t2` `t2p5` `t3` `t3p5` `t4`
  - `t2`
  - 5 + 5 installed pairs
* - `dial`<br>mechanism
  - Knob geometry: `flat` `round`
  - `flat`
  - 2
* - `dial_push_down_to_turn`<br>mechanism
  - Knob geometry: `flat` `round`
  - `flat`
  - 2
* - `dial_snap_to_position`<br>mechanism
  - Knob geometry: `flat` `round`
  - `flat`
  - 2
* - `door`<br>mechanism
  - The modules on its leaf, `<doorknob variant>-<lock variant>`: every doorknob variant with `u90`, and `s5-u60-knob1d55` with `u180` `u270` `u360`
  - `s5-u60-knob1d55-u90`
  - 123 configurations
* - `doorknob_module`<br>mechanism
  - Rotation force: `s5` `s7p5` `s10`<br>Amount of rotation to unlock: `u40` `u48` `u60` `u72` `u80`<br>Door handle geometry: `handle1` `handle2`<br>Doorknob geometry: `knob1d60` `knob1d55` `knob1d50` `knob2d60` `knob2d55` `knob2d50`
  - `s5-u40-handle1`
  - 120
* - `lightbulb_1`<br>free part
  - Lightbulb geometry: `d55` `d60` `d65`<br>Amount of rotation to tighten: `t2` `t2p5` `t3` `t3p5` `t4`
  - `d55-t2`
  - 15
* - `lightbulb_2`<br>free part
  - Lightbulb geometry: `d45` `d50` `d55`<br>Amount of rotation to tighten: `t2` `t2p5` `t3` `t3p5` `t4`
  - `d45-t2`
  - 15
* - `lightbulb_3`<br>free part
  - Lightbulb geometry: `d70` `d80` `d90`<br>Amount of rotation to tighten: `t2` `t2p5` `t3` `t3p5` `t4`
  - `d70-t2`
  - 15
* - `lightbulb_slot`<br>fixed
  - Amount of rotation to tighten: `t2` `t2p5` `t3` `t3p5` `t4`
  - `t2`
  - 5 + 45 installed pairs
* - `lock_module`<br>mechanism
  - Amount of rotation to unlock: `u90` `u180` `u270` `u360`
  - `u90`
  - 4
* - `outlet`<br>mechanism
  - Insertion force: `f0p4` `f0p7` `f0p85` `f1`
  - `f0p4`
  - 4
* - `screw`<br>free part
  - Screw length: `l6p5` `l7p5`
  - `l6p5`
  - 2
* - `usb_slot`<br>mechanism
  - Insertion force: `f0p2` `f0p4` `f0p6`
  - `f0p2`
  - 3
```

**Objects without variants:**
* **Free parts (25):** `allen_key`, `card`, `charging_block_1`, `charging_block_2`, `charging_block_3`, `charging_block_4`, `charging_block_5`, `chopstick`, `cup`, `fork`, `key_1`, `key_2`, `key_3`, `key_fob`, `keyring`, `knife`, `nut`, `ruler`, `screwdriver`, `spoon`, `usb_stick_1`, `usb_stick_2`, `usb_stick_3`, `usb_stick_4`, `wrench`.
* **Fixed parts (7):** `card_holder`, `fastener_bin`, `hanging_board`, `platform`, `toy_assembly_block` (3 installed pairs), `utensil_bin_horizontal`, `utensil_bin_vertical`.
* **Mechanisms (1):** `ethernet_plug_and_slot`.

## How the physics is checked

ContactBench simulates in Newton with MuJoCo Warp at 1/1920 s, with contacts on the real mesh shapes. DexSuite
runs Genesis 0.4.3 at 1-2 ms and collides convex shapes. So every printed spring, stop, gear and thread is rebuilt
as a joint with ContactBench's parameters, and every fit that matters (slots, mouths, keyways) as convex shapes
measured on the CAD. Each mechanism is then tested two ways: the joint law alone (rates, preloads, stops, ratios),
and ContactBench's own probe (push, insert, turn), compared with ContactBench's numbers and the paper's
measurements.

| Family | Genesis 0.4.3 vs the reference |
|---|---|
| Doorknob module (120 variants) | push force -1.2 to -2.2 % on average vs ContactBench at dt 1-2 ms; the spring alone within 0.3 %; the paper's printed handles 5.01-9.54 N, Genesis 4.98-9.06 N |
| Door, lock module, keys | lock angle and friction within 0.15 %, turned by key within 0.3 %; the bolts release within 0.5 % of ContactBench's angles |
| Ethernet plug and slot | insertion force -13 to +15 % along the stroke (mean +1 %), peak +13 % |
| Dials | standard: 1.03-1.06 N·m to start (ContactBench 1.04); snap: 0.6 N·m out of a detent (0.58), 1.7 N·m over a corner (1.65); push-down: turns at 0.27 N·m, against ContactBench's 0.19 and its Coulomb estimate 0.28 |
| Outlet, USB slot | steady insertion force -9.4 to +0.5 % vs ContactBench; -11.5 to +11.7 % vs the paper's printed outlet |
| Threaded pairs | travel per turn within 0.0001 % and turns to the thread end within 0.07 % of the CAD (which runs 2.7-5.6 % past the kit's label) |

What a task should know:
* **Mean forces are right; instantaneous ones chatter.** Genesis drops a sliding contact for single steps, so
  forces are right averaged over a 60 Hz frame, not step by step.
* **Insert plugs at ContactBench's speeds.** The outlet's and USB slot's sprung parts carry near-critical damping so
  that Genesis stays stable. A faster plug meets a damping force too: in the USB slot about 2 N at 5 mm/s and 20 N
  at 50 mm/s.
* **A loose USB stick needs a conditioning mass.** The printed 1.5 g stick sinks into the stiff jaws and holds
  30-70 % too weakly; ContactBench gives it 15 g.
* **Stop driving a seated thread.** A seated part that keeps being driven slowly gains preload: tightened and
  released, a cap or bulb then takes 17-26 % more torque to loosen. Stop once `hook.seated`.
* **A thread start is a switch.** Genesis collides convex shapes, so a loose cap cannot find its thread by
  contact. In the cap, bulb and nut tasks, a free part that sits on its thread start (coaxial within 0.48 mm,
  tilted under 0.75 deg) and is turned the engaging way is switched onto the kit's installed thread joint; turned
  back past the start, it comes off again. From then on it turns on the kit's lead, seat and friction.
* **Tool-driven threads carry slide armature.** In float32 a 1-2 g screw or nut under a rigid tool could leave its
  thread for a step (the Allen key once shot a screw 25 mm up at 12.8 m/s). Their slides are topped up to 100 g,
  with the seat retuned so its stiffness, damping and ratchet stay as built; the turning inertia grows 1.2 %.
* **Kit erratum.** Bottle 1's "3 revolutions" files carry the 2.5-revolution thread (3.73 mm per turn), so that cap
  comes off after 2.59 turns. It is modelled as printed and flagged in the manifest.

Each family's full numbers are in `docs/contactbench.md` on the branch, and the tests in `tests/contactbench/`.

## Credits

The objects, their variants and their physical parameters are ContactBench's: Jingyi Xiang, Yixuan Wang, Jeannette
Bohg and Wenzhen Yuan, *ContactBench 1.0: A Benchmark for Everyday Contact-Rich Robotic Manipulation*
([arXiv:2610.24512](https://arxiv.org/abs/2610.24512), [project page](https://jingyi-xiang.github.io/contactbench/)),
and the [contactbench-sim](https://github.com/Michaelwyx/contactbench-sim) transcription of the kit (MIT licence,
Copyright (c) 2026 Yixuan Wang). DexSuite generates its files from that kit with
`scripts/assets/contactbench/build.py`.
