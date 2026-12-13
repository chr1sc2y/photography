# Curation

How photos are chosen for the site, and what has already been decided. The maintainer decides; the
owner can overrule any choice. Update this file in the same commit as any change to the photos.

## Standard

The owner wants a generous selection, so keep looking through the archive for more, but never
lower the bar to reach a number. Variety, a new species or a new place is not a reason by itself: ask
whether the photo would stop someone who has never been there. A photo goes up only if it has all of these:

- A clear subject or a strong visual rhythm, readable at thumbnail size.
- Good light, atmosphere or a distinctive moment. A correct record of a place is not enough.
- Clean at full size: subject sharp, no dust spots in the sky, no halos, level horizon, no heavy
  noise or over-strong colour grading.
- Something its album does not already have. Between near-duplicates, keep the stronger one.

Judge each album as a set as well. Take a live photo down if it is the weakest in its album and a
better one replaces it, or if it would not pass this list today. Balanced album sizes are not a goal.

**Order.** Most web copies have no capture date, so order is set by hand: `sort_by: Params.weight` and
a `weight` per photo in `index.md`. Open with the strongest five, mix subjects, colours and aerials,
and keep similar scenes apart. Give new photos a place in the sequence, not just the end.

## Reviewing a Batch

1. Collect candidates from the owner's finished exports. Do not use damaged files, phone snapshots,
   raw files or photos that have not been edited.
2. Ask a second agent, on a strong vision model, to score every candidate and every live photo out
   of 10. Remove names that reveal your own ranking, and do not tell it your view.
   Have it save its scores to a file as it goes; a long review can stall.
3. Compare the two opinions. Look again at each disagreement and settle it with a reason. If neither
   side is convinced, leave a candidate out, or leave a live photo up.
4. Check each addition at 100% on the subject and in plain sky.
5. Publish, then tell the owner what went up and what came down, with one line on each.

Small dust spots may be cleaned in the website copy. Never change the owner's original files.

## People

- Photos where a private person is recognisable and is the main subject: do not add new ones unless
  the owner names the photo. Small figures, silhouettes and people seen from behind are fine.
- **Nature has no people** as a focal point, however small or seen from behind (owner,
  2026-12-13). The one exception the owner kept is DSC05184, the angler on the rocks.
- Never put a person's name in a filename, caption, commit message or document here.

## Owner's Choices

Do not reverse these without asking.

- **Picked by the owner (2026-12):** Animals DSC08784, DSC09272, EUR00139, EUR04596, EUR06185,
  EUR06426, EUR06475, EUR07720. Cities DJI_20240402094617_0015_D, DSC06475, DSC07632, DSC09874,
  DSCF0503, DSCF3461. Nature DJI_20240404130334_0020_D, DJI_20241226160909_0004_D,
  DJI_20251102114530_0114_D, DSC01186, DSC05184,
  DSC08756. Portrait DSC00128.
- **Turned down by the owner:** EUR05243 (hyena), DSCF3468 (Flinders Street), DSC02515, DSCF0563,
  and the Nature photos with a person: DSC05481, DSC00899. Also Cities DSC03192
  (church window), as too ordinary.

## Decision Log

### 2026-12-13: angler restored, 87 to 88 photos

The owner kept Nature DSC05184 and confirmed the other removals below.

### 2026-12-13: stricter second look, 100 to 87 photos

The owner called DSC03192 ordinary. The expansion had let in photos for variety, so the new ones were
judged again and the weak ones came down.

| Removed | Reason |
| --- | --- |
| Cities DSC03192, DSC09864, DSC08429, DSC00286, DSC06678 | Plain window; tourist views of taxis, a shelter, a market and a water town |
| Nature DSC09961, DSC07083 | Busy park scenes |
| Nature DSC00863, DSC03854 | Landmark in flat noon light; heavy grade with houses and power lines |
| Nature DSC01038, DJI_20240403135236_0017_D | Weaker repeat of DSC01186; dune with cars and no focal point |
| Animals DSC05543, DSC06449 | Close, but plain portraits with distracting surroundings |

### 2026-12-13: people removed from Nature, 103 to 100 photos

The owner asked for Nature photos with a person in them to come down: DSC05481 (walkway), DSC05184
(angler) and DSC00899 (figure in lavender). DSC07831 (buggy) and DSC07770 (distant camel riders)
stayed, because the vehicle and the dune are the subject.

### 2026-12-13: expansion, 54 to 103 photos

The owner asked for more photos. 1,631 finished exports were screened by two reviewers, 66 made the
shortlist, and 49 went up. Nothing came down. Four albums now have a hand-set order.

| Album | Added |
| --- | --- |
| Animals (11) | New species: EUR08412 giraffes, EUR08023 gazelles, EUR08425 buffalo, EUR00872 pelican, DSC05818 koala, DSC05543 kookaburra, DSC08113 wagtail, DSC08058 gull, DSC06449 monkeys. New behaviour: EUR00135 zebras resting, DSC09295 two kites fighting |
| Cities (12) | Asia and architecture: DSC09781 courtyard, DSC09755 dome, DSC06660 blossom wall, DSC06678 water town, DSC09864 taxis, DSC00286 night market, DSC09843 crane and bridge. Melbourne, Sydney and Victoria: DJI_20231229203236_0023_D piles, DJI_20240307190644_0017_D dome at sunset, DSC03192 window, DSC04423 lamp, DSC08429 shelter |
| Fireworks (3) | DSC01308 over a bridge, Fireworks-5, Fireworks-9 |
| Nature (23) | Aerials: DJI_20240225163553_0018_D, DJI_20240403135236_0017_D, DJI_20250502110440_0008_D, DJI_20250502110847_0015_D, DJI_20250502140909_0057_D, DJI_20251225180718_0030_D. Mountains and water: DSCF2490, DSC07982, DSC00863, DSC08712, DSC06468, DSC01038, DSC05344, DSC05481. Forest, flowers and autumn: DSC02778, DSC05040, DSC02950, DSC03854, DSC09961, DSC07083, DSC09885, DSC08614. Desert: DSC07831 |

Dust cleaned in the website copies of DSC08712, DSC09295, DSC08113 and DSC08058. DSC07083 is cropped
at the bottom to remove a stray object.

Close calls left out: EUR00785's twin frame of the fish eagle; topi herd at sunset (repeats
EUR00139); flying swan (smeared water); a second Hong Kong taxi street; star lanterns (repeats
DSC00286); red-graded bridge reflection; daytime Opera House with ferry (enough Sydney Harbour);
winding river in flat light; Twelve Apostles in hard light; a second pink lake, coast road and
Lakes Entrance aerial (repeat live photos).

### 2026-12-13: first full review, 59 to 54 photos

Two reviewers scored 59 live photos and 43 candidates, and agreed on this list.

| Added | Reason |
| --- | --- |
| Animals EUR04965 | Elephants with egrets, warm light; highest score of the batch |
| Animals EUR06573 | Cheetah walking towards the camera; the others are in trees |
| Animals EUR05789 | Leopard in cover, direct gaze; new species |
| Animals EUR08327 | Three topi on a mound; graphic shape |
| Cities DSC06414-Enhanced-NR | Night platform with the Opera House behind the walkers |
| Cities DSC03177 | Cellist mirrored in a cathedral floor |
| Cities DSC09388 | Park sunset with silhouettes |
| Nature DSC05184 | Lone fisherman above the surf; scale |
| Nature DSCF1769 | Cloud tower at dusk |

| Removed | Reason |
| --- | --- |
| Animals 1, EUR08872 | Indoor snapshot; herd without a focal point |
| Astro 1, DSC05429 | No foreground and a colour cast; weaker repeat of DSC05420 |
| Cities 1, DSC01862, DSC09862, DJI_20240203201127_0021_D | Record shots in flat or hard light |
| Cities DSC07595 | Same scene as DSC07632, which is stronger |
| Nature DSCF3113, DSCF2799 | No clear subject |
| Nature DSC07828 | Empty dune with dust spots |
| Portrait DSC00090, DSC09539 | Blown backlight; flat light and a busy background |

Covers changed: Cities to DSCF0503, Portrait to DSC01993. Dust cleaned in Nature DSC07770.

Close calls left out: DSC03876 (red church in autumn, clutter at the base), EUR09919 (repeats
EUR00139), DSC00884 (repeats DSC00899), DSC09837 (hard noon light), DSC03841 (heavy grade),
DSC08476 (many dust spots in the sky).

## Weak Spots to Fill

Astro (3) and Portrait (5) are thin. The archive holds no unused astro export that is good enough, so
new ones need editing or shooting first. Nature leans on Australian coast and Cities on Sydney Harbour.
