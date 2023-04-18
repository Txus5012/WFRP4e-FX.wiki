## Dependencies

This part of the module requires the modules [Token Magic FX](https://github.com/Feu-Secret/Tokenmagic), [Automated Animations](https://github.com/otigon/automated-jb2a-animations) with its dependencies and [Advanced Macros](https://github.com/League-of-Foundry-Developers/fvtt-advanced-macros).

## Import Macros
You can import the macros using the [Adventure compendium](https://github.com/Txus5012/WFRP4e-FX/wiki/Adventure-Compendiums).

If you prefer to install them manually: Right-click in the  WFRP4e FX Macros compendium and Import All Content.

![Import](https://user-images.githubusercontent.com/87753744/174758642-15635fd7-6591-46dd-ac0a-e9f54a5f59cf.jpg)

You don't need to place any of these macros in the Macro Bar, but they must be in your world's database.
## Autorecognition Menu
Then you must add these macros to the autorecognition menu of Automated Animations.

Configure Settings => Module Settings => Automated Animations => Configure Automated Animations => Menu Manager => Merge Menu

![Automatic Recognition](https://user-images.githubusercontent.com/87753744/194919140-69ac194f-3c1a-4a51-9d2f-7445eb5fd1ac.jpg)

Pick one of the files I added inside the module. They are in the modules\wfrp4e-fx\autoanimations folder. There is an English and a Spanish file, choose the latter if you are using my [spanish translation of the system](https://github.com/Txus5012/WFRP4e-Castellano). **Update**: Since v1.1.4 there is a Polish file too. Thanks to silentmark!

In Choose Menus Import select only "Active Effects", selecting any other option will throw an error.

![A-A Import](https://user-images.githubusercontent.com/87753744/194919397-59c6bda1-4234-46fa-8cf3-d0780618fd1e.jpg)

The effects are now added in the Active Effects tab and ready to use.

![A-A Import Result](https://user-images.githubusercontent.com/87753744/194919374-7135c8b9-d222-41bc-9524-4b686c3aa441.jpg)


## Delete Effects
To delete a specific effect, just remove it from the Active Effects tab and Submit.

## Affect light and vision
Since version 1.1.5 there is a module setting that makes light and vision changes optional. Active by default.

If active, the Ablaze condition creates a light source and the Unconscious condition removes the token's sight.

## Token must be Selected

The animation is applied to selected tokens. So if you want to use an effect that applies a Condition ("Apply Lore of Fire" button, for example). You should **Select and Target** the token(s) to show the animation.

## Compatibility with Combat Carousel

If you are using Combat Carousel module, uncheck Control Active Combatant's Token or the effect will always be applied to the active combatant.
![CC](https://user-images.githubusercontent.com/87753744/178443373-04f39b33-2aec-4a92-a797-4500e55eb076.jpg)
 