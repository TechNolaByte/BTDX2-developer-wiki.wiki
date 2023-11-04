# Terminology
**Tower Type** refers to a tower in the broad sense.<br>
IE, "Dart", "Tack", "Sniper", etc.

**Tower State** refers to a tower in the specific sense.<br>
IE, "Dart4", "Dart11", "Dart11SMFC"

# Finding these values
**Tower Type** is self explanatory. Find them listed in <br>
**Tower State** usually ranges from 0-11, representing the upgrade tiers.<br>
The shop considers these states when laying out paths and upgrades.<br>
            0 - no upgrade<br>
         1, 2 - first two upgrades before path split<br>
      3, 4, 5 - left path<br>
      6, 7, 8 - middle path<br>
    9, 10, 11 - right path<br>
Any other state will not be considered an upgrade, but will exist.<br>
This is useful for transformations, such as super monkey fan club.<br>

# In the codebase
**Tower Type** was refered to as *towerID*<br>
**Tower State**, just the numbers/suffix is refered to as *upgradeState* or *state*. But the total name of *towerID*+*state* is refered to as *towerTag* or, in reference to which skin/brain the tower has, as *Skin_key* or *Brain_key*.<br>