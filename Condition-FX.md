## Dependencies

This part of the module requires the modules [Token Magic FX](https://github.com/Feu-Secret/Tokenmagic), [Automated Animations](https://github.com/otigon/automated-jb2a-animations) with its dependencies and [Advanced Macros](https://github.com/League-of-Foundry-Developers/fvtt-advanced-macros).

## Import Macros
First Right-click in the  WFRP4e FX Macros compendium and Import All Content. You don't need to place any of these macros in the Macro Bar, but they must be in your world's database.

![Import](https://user-images.githubusercontent.com/87753744/174758642-15635fd7-6591-46dd-ac0a-e9f54a5f59cf.jpg)

## Autorecognition Menu
Then you must add these macros to the autorecognition menu of Automated Animations.

Configure Settings => Module Settings => Automated Animations => Configure Automated Animations => Overwrite/Merge Menu

![Merge](https://user-images.githubusercontent.com/87753744/174759510-24a8b9b5-be73-4b23-9c7f-5ee2717b56ac.jpg)

Pick one of the files I added inside the module. They are in the modules\wfrp4e-fx\autoanimations folder. There is an English and a Spanish file, choose the latter if you are using my [spanish translation of the system](https://github.com/Txus5012/WFRP4e-Castellano). **Update**: Since v1.1.4 there is a Polish file too. Thanks to silentmark!

Then click in the Merge button (as the warning says, pressing the overwrite button will delete your existing menu). The effects are now added in the Active Effects tab and ready to use.

![Active Effects](https://user-images.githubusercontent.com/87753744/174762708-4306cf0e-0e16-4fbc-b2dd-b3418950456f.jpg)

## Delete Effects
To delete a specific effect, just remove it from the Active Effects tab and Submit.

## Token must be Selected

The animation is applied to selected tokens. So if you want to use an effect that applies a Condition ("Apply Lore of Fire" button, for example). You should Select and Target the token(s) to show the animation.

## Compatibility with Combat Carousel

If you are using Combat Carousel module, uncheck Control Active Combatant's Token or the effect will always be applied to the active combatant.
![CC](https://user-images.githubusercontent.com/87753744/178443373-04f39b33-2aec-4a92-a797-4500e55eb076.jpg)
 