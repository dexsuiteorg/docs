---
myst:
  html_meta:
    description: "ContactBench in DexSuite: the 49 printed objects of the ContactBench 1.0 kit as Genesis assets, every variant in the name, every mechanism's forces checked."
---

# ContactBench

<span class="ds-chip blue">objects</span><span class="ds-chip">branch contactbench</span>

<p class="ds-lede">The printable kit of ContactBench 1.0: 49 3D-printed objects whose springs, locks, plugs and
threads were measured on the printed parts, as DexSuite objects for Genesis 0.4.3. Every variant is in the name,
and every mechanism's forces are checked against ContactBench and the paper.</p>

<figure><video class="ds-video" src="../_static/clips/contactbench.mp4" poster="../_static/clips/contactbench.jpg" muted loop playsinline preload="none"></video><figcaption>The Franka with the UMI gripper turns a door handle, a dial and a bottle cap, then kit variants move on their own. Posed with inverse kinematics, not a physics rollout: these tasks have no controller yet.</figcaption></figure>

:::{note}
ContactBench is on the `contactbench` branch of DexSuite, not yet in a release or in the pip package:
`git clone -b contactbench https://github.com/anashoussaini/Dexsuite.git`, then `pip install -e .` in the clone.
No task environments are registered yet; the objects load into any scene.
:::

## At a glance

<dl class="ds-spec">
<dt>Source</dt><dd><a href="https://jingyi-xiang.github.io/contactbench/">ContactBench 1.0</a> (Xiang, Wang, Bohg, Yuan; arXiv:2610.24512), from <a href="https://github.com/Michaelwyx/contactbench-sim">contactbench-sim</a> (MIT)</dd>
<dt>Objects</dt><dd>49: 29 free parts, 8 fixed parts, 3 bottles (bottle and cap), 9 mechanisms</dd>
<dt>Variants</dt><dd>241, plus the door's 123 configurations and 66 threaded pairs installed on their static part</dd>
<dt>Simulator</dt><dd>Genesis 0.4.3</dd>
<dt>Files</dt><dd><code>dexsuite/models/objects/contactbench/</code>, one MJCF per variant and a <code>manifest.json</code> with every value and where it comes from</dd>
<dt>Code</dt><dd><code>dexsuite/utils/contactbench.py</code></dd>
<dt>Tasks</dt><dd>None registered yet</dd>
</dl>

<figure><a href="../_static/contactbench/kit.webp"><img class="ds-render" src="../_static/contactbench/kit.webp" alt="The 49 ContactBench objects in DexSuite, the default variant of each, rendered in Genesis"></a><figcaption>The default variant of each of the 49 objects, rendered in Genesis. Open the image for the names and sizes.</figcaption></figure>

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

Task environments will carry the variant in their name too, `cb_<task>-<tokens>`, once they are registered.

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
* **Free parts (24):** `allen_key`, `card`, `charging_block_1`, `charging_block_2`, `charging_block_3`, `charging_block_4`, `chopstick`, `cup`, `fork`, `key_1`, `key_2`, `key_3`, `key_fob`, `keyring`, `knife`, `nut`, `ruler`, `screwdriver`, `spoon`, `usb_stick_1`, `usb_stick_2`, `usb_stick_3`, `usb_stick_4`, `wrench`.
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
* **No threading by contact.** Genesis collides convex shapes, so a loose cap cannot be screwed onto its bottle.
  Turning tasks start from the installed pairs; the rigid caps, bulbs and nuts stay free parts for pick-and-place.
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
