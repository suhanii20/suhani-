# Batik Fold Lab

An interactive website for trying out fold-and-dip wax resist (crackle batik) before working on real fabric.

Open `index.html` in a browser. There's nothing to install and no build step.

## How it works

1. **Fold**: add folds (vertical, horizontal, diagonal or any angle). Each fold is made on the bundle folded so far, just like real cloth. The fold plan shows where the creases fall.
2. **Wax**: dip the whole bundle, one edge, a corner or all outer edges. Set the depth, coverage, thickness, number of dips and brittleness (wax type and how cold it is).
3. **Crack**: set the unfolding direction and roughness, crack density, length, branching and width, how closely cracks follow the creases, "fold echo" (cracks mirrored across the folded layers), dye bleed, and flakes of wax that break off.
4. **Dye**: up to 4 dye rounds, each waxed and cracked again, so colours build up in layers.
5. **Motif**: block-printed rings, dots, flowers or lattice, used as a resist or as dark print, plus border bands.
6. **Chance**: how much outcomes made from the same recipe differ.

Each outcome has a number (seed): the same recipe with the same number always gives the same cloth. "New outcome" and the variation strip show other cloths made from the same recipe. "Recipe for real cloth" writes the settings out as steps the artisan can follow. "Keep in collection" saves favourites in the browser.

Wax folding uses real reflection geometry, so wax reach and mirrored cracks line up with the creases. The cracks themselves are generated randomly rather than physically simulated: the aim is discovery, not an exact copy of the process.
