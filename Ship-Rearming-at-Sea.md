# Ship Rearming at Sea

A helicopter flies a naval munitions crate to a friendly ship and stays on the deck for 15 minutes. That gives the ship one rearm load: 20% of every weapon.

**Where to find it:** the plugin **Ship rearming at sea (helicopter)** (on by default) in the plugin settings. In DCS: **F10 → Ship Weapons** and **F10 → Naval munitions**.

## How it works

1. Land at a friendly base: **F10 → Naval munitions → Load crate**. The crate is 500 kg of internal cargo (light enough for a UH-1H with full fuel) and costs the base 50 ammunition.
2. Fly to a friendly ship and land within 150 m of its centre.
3. Stay on the deck 15 minutes: one load is delivered. **Crate status** shows progress; **Return crate** hands an unused crate back at a base.
4. **F10 → Ship Weapons → <ship> → Ammo Status** shows rounds left per weapon, a load bar and the rearm state.

## Rules and numbers

- One load per ship group every 30 minutes.
- If DCS allows scripts to add ammo, each load adds 20% at once. Otherwise loads are counted, and when enough are delivered to refill the emptiest weapon, the group respawns in place fully armed (once no helicopter is on its deck). The mode used is written to `dcs.log` at mission start.
- Damaged ships aren't rearmed, and groups with a carrier or LHA are never rearmed at sea.
- REDFOR ships rearm on their own when a weapon drops below 25%. Plugin option **REDFOR ships rearm automatically** (on by default) turns this off.
- After the mission, crates loaded and not returned are charged to their base's ammunition. The debrief lists crates taken and delivered.

**Limits:** ammo doesn't carry over between missions; DCS starts every ship full. Not yet tested in DCS: the respawn rearm and the 500 kg crate weight.
