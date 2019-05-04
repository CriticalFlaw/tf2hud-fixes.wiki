* **Pull Request**: https://github.com/CriticalFlaw/TF2-HUD-Fix/pull/1 (**Fixed by**: [FlaminSarge](https://github.com/FlaminSarge))
* **Code Change**: https://github.com/CriticalFlaw/TF2-HUD-Fix/pull/1/commits/083dc2435b78fd8bf6bf29689e217d4130f21ed0
* **Issue**: The item tooltips in the Item Selection page get cutoff by the footer
* **Fix**: In `resource/ui/itemselectionpanel.res` reduce the allotted height of the item selection panel to not extend into the footer

### BEFORE:
![BEFORE](https://user-images.githubusercontent.com/2764675/56782746-4ebc4b00-679d-11e9-99fd-547ee60548cd.png)

### AFTER:
![AFTER](https://user-images.githubusercontent.com/2764675/56782990-61834f80-679e-11e9-8c59-95a4d7736378.png)