
## 1. Step 1 – Look for rotations 

Identify "interesting" points and mentally rotate the pattern around that point.

- If a full turn repeats after:
    - 180°: **2-fold** rotation → the orbifold has a “2”.
    - 120°: **3-fold** rotation → the orbifold has a “3”.
    - 90°: **4-fold** rotation → the orbifold has a “4”.
    - 60°: **6-fold** rotation → the orbifold has a “6”.

Heuristic:

- Find the **smallest nontrivial rotation** that appears anywhere:
    - Smallest is 6-fold → the symbol will contain “6” (632 or *632).
    - Smallest is 4-fold → the symbol will contain “4” (442, *442 or 4*2).
    - Smallest is 3-fold → the symbol will contain “3” (333, *333 or 3*3).
    - Smallest is 2fold → the symbol will have only 2s (2222, *2222, 2*22, 22*, 22×).

Circle visible rotation centers in colored pen: all order-6 one color, order-4 another, etc.

***

## 2. Step 2 – Look for mirror lines (the asterisk *)

Hunt for mirror symmetry: can you place a straight line so that the picture reflects exactly across it?

- If there is **any mirror line at all**, the symbol has a “*” (asterisk) somewhere.
- If there is **no mirror line**, there is **no “*”**.

Quick mirror tests:

- Vertical mirrors: left and right sides of a motif match like a face.
- Horizontal mirrors: top and bottom match.
- Diagonal mirrors: try a 45° or 60° slanted line through a motif.

So, for example:

- “I see at least one mirror line” → answer must be one of: *632, *442, 4*2, *333, 3*3, *2222, 2*22, 22*, **, *×.
- “I see no mirror line” → answer must be one of: 632, 442, 333, 2222, ××, o.

***

## 3. Step 3 – If mirrors exist, where are the rotation centers?

Use this rule-of-thumb table:

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;">Visual cue you tell them to test</th>
<th style="text-align: left;">Likely orbifold symbol</th>
<th style="text-align: left;">Short description to share</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">6-fold rotations and mirrors, mirrors go
<strong>through</strong> the 6-fold centers</td>
<td style="text-align: left;">*632</td>
<td style="text-align: left;">Snowflake-like, mirrors all pass through
main centers. </td>
</tr>
<tr>
<td style="text-align: left;">4-fold rotations and mirrors, mirrors
through 4-fold centers, mirrors at 45° too</td>
<td style="text-align: left;">*442</td>
<td style="text-align: left;">Checkerboard or cross with mirrors in 4
directions. </td>
</tr>
<tr>
<td style="text-align: left;">4-fold rotations, mirrors in two
perpendicular directions, but <strong>not</strong> all directions
through 4-fold centers</td>
<td style="text-align: left;">4*2</td>
<td style="text-align: left;">Square patterns with some mirrors
“missing”, often with glide reflections too. </td>
</tr>
<tr>
<td style="text-align: left;">3-fold rotations, lots of mirrors, some
3-centers <strong>not</strong> lying on a mirror line</td>
<td style="text-align: left;">3*3</td>
<td style="text-align: left;">Triangular motif with mirrors, but some
3-centers sit “between” mirror lines. </td>
</tr>
<tr>
<td style="text-align: left;">3-fold rotations, mirrors everywhere,
every 3-center on a mirror</td>
<td style="text-align: left;">*333</td>
<td style="text-align: left;">Triangular kaleidoscope with every
3-center on a mirror line. </td>
</tr>
<tr>
<td style="text-align: left;">only 2-fold rotations, mirrors in a grid
(both directions), no glides</td>
<td style="text-align: left;">*2222</td>
<td style="text-align: left;">Typical “brick corner” or pure orthogonal
mirror grid. </td>
</tr>
<tr>
<td style="text-align: left;">only 2-fold rotations, mirrors both
directions, plus 2-fold centers <strong>off</strong> mirror lines</td>
<td style="text-align: left;">2*22</td>
<td style="text-align: left;">Looks like *2222 but with extra rotation
centers floating between mirror lines. </td>
</tr>
<tr>
<td style="text-align: left;">only 2-fold rotations, mirrors in just one
direction, plus glides</td>
<td style="text-align: left;">22*</td>
<td style="text-align: left;">Stripe-like with mirrors in one direction
but 2-fold spots between. </td>
</tr>
<tr>
<td style="text-align: left;">no rotations &gt; 1, mirror in one
direction only, no glides</td>
<td style="text-align: left;">**</td>
<td style="text-align: left;">Simple mirror-strip pattern (frieze-like
walls). </td>
</tr>
<tr>
<td style="text-align: left;">no rotations &gt; 1, mirror in one
direction, glide in the same direction, “offset reflection”</td>
<td style="text-align: left;">*×</td>
<td style="text-align: left;">Pattern looks like reflected and then
shifted along the mirror. </td>
</tr>
</tbody>
</table>

***

## 4. Step 4 – If no mirrors ask about glides and special points

1. “Do you see any rotation center?”
    - 6-fold → 632.
    - 4-fold → 442.
    - 3-fold → 333.
    - 2-fold → 2222.
2. “If you see no rotation centers at all:”
    - Look for a **glide reflection**: reflect across a line, then slide along it, pattern matches.
    - If you see glides in some direction → very likely ×× (two glide directions).
    - If you see **only translations** (pure sliding symmetry, like a wallpaper with no flips or glides) → o.

***

## 5. A simple 6-question “decision tree” cheat sheet

1. Can you find **any center** where a 180°, 120°, 90°, or 60° turn leaves the pattern unchanged?
    - If no → go to Q5.
2. What is the **smallest** such angle? (60°, 90°, 120°, 180° → 6, 4, 3, 2.)
3. Do you see **any mirror line**?
    - If no → pick from 632 / 442 / 333 / 2222 using your smallest angle.
4. If yes (mirrors exist), circle a few rotation centers and mark mirror lines. Do mirrors go through all “main” rotation centers of highest order?
    - If yes → patterns like *632, *442, *333, *2222
    - If no → patterns like 4*2, 3*3, 2*22, 22*
5. If there are **no rotation centers at all**, but there **is** at least one mirror:
    - If mirrors only, no glides → **
    - If mirror + glide in same direction → *×
6. If there are **no rotation centers and no mirrors**:
    - If you see a glide → ××
    - If only translations → o

![WallpaperIdGuide](./wallpaper-id-guide.png)

[More details](https://en.wikipedia.org/wiki/Wallpaper_group)

<div align="center">⁂</div>

