# Save Backups

Every time a turn ends, the game autosaves (as standard Retribution does) and also keeps a **copy per turn**, so you can go back to an earlier turn, for example after a crashed or aborted mission.

**Where to find it:** `Saved Games\DCS\Retribution\Saves\TurnBackups\<campaign name>\`

```text
Saves\
  autosave.retribution              <- always the latest turn (standard)
  TurnBackups\
    Operation Danica\
      turn_010.retribution
      turn_011.retribution
      turn_012.retribution          <- the start of turn 12
    Caucasus - Black Sea\
      ...
```

## How it works

1. When you end a turn (after a mission or by skipping), the game saves `autosave.retribution` as usual.
2. It then copies that save to `TurnBackups\<campaign>\turn_NNN.retribution`, where NNN is the turn that's just starting.
3. If the folder now has more backups than **Save backups to keep**, the oldest are deleted.

## Going back to an earlier turn

1. **File → Open** (or Load Game) and pick the `turn_NNN.retribution` you want from `TurnBackups\<campaign>`.
2. Save it under a new name (**Save As**) before you continue, so the backup itself stays untouched.
3. Carry on from there. The backups of later turns are overwritten as you replay them.

## Rules and numbers

- **Setting:** Settings → Campaign Management → General → **Save backups to keep (one per turn)**. Default 10, range 0–100. **0** switches the backups off.
- Each campaign has its own folder, named after the campaign (or the save file's name if the campaign has none), so two campaigns never delete each other's backups.
- Only files named `turn_NNN.retribution` are ever deleted; anything else you put in the folder is left alone.
- A backup that fails (e.g. disk full) is written to the log and never stops the turn.
- Each backup is a full save, a few MB each.
