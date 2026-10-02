# Turn Report and Discord

## Turn report

The **Turn report** toolbar button, or the **Turn report…** button in the debrief window, shows one page per turn. The last 30 turns are kept.

![Turn report window](images/turn-report-window.png)

Each page covers:
- losses of both sides (OwnFor / OpFor);
- captures and convoys;
- supply flights;
- fuel used by sorties;
- weapons used;
- depot and SAM damage;
- recon;
- enemy logistics (resupply, repairs, grounded packages);
- your bases short of supply.

Red lines are losses and things that ran out; amber lines are low stock and grounded packages.

The debrief window doesn't list every logistics change: it says how many there were and shows only the important ones (out of stock, lost, captured, failed, destroyed, grounded). The full list is in the turn report.

A **skipped turn** has no debrief window, so the lines queued for it (convoys arriving, captures) are put in that turn's report instead of turning up in the next debrief.

## Copy for Discord

At the bottom of the Turn report window, **Copy for Discord** puts the turn you're looking at on the clipboard as Discord text. Paste it into your channel.

What it looks like in Discord:

```text
**Operation Danica – Turn 5**  (12 Jun 1985 14:00)

    Losses          Own  Enemy
    Aircraft          1      5
    Ground objects    0      3

**Logistics:** 412 fuel used · 26 weapons used · 2 deliveries

**Captures and convoys**
- Kobuleti captured by BLUEFOR

**Your bases short of supply**
- Senaki-Kolkhi: LOW (fuel 31%)
```

- The title uses the campaign name and the mission's date and time.
- The losses table is sent as a code block, so the columns line up in Discord.
- The **Logistics** line comes from the Campaign tab's numbers for that turn (fuel used, weapons used, stock lost to strikes, deliveries, transfers lost). It's left out when there's nothing to report.
- Text that Discord would turn into formatting (`*`, `_`, `|`, `~`…) is escaped, so it shows as written.

**Long reports.** Discord allows 2,000 characters per message. A longer report is split into parts, between sections, never in the middle of the losses table. The button then reads **Copy part 2 of 3**: paste part 1, click, paste part 2, and so on. After the last part it goes back to **Copy for Discord**.

## Charts image

In **Logistics → Campaign**:

- **Copy charts image** copies a picture of the headline numbers and charts. Paste it into Discord right under the text.
- **Save charts as image…** saves the same picture as a PNG (default name `turn_<N>_logistics.png` in the Saves folder).

![Charts image](images/campaign-charts.png)
