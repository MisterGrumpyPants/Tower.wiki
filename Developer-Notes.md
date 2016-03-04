This page is for developers only.  If you're not a dev, go [Home](Home)!

Here is where new features may be suggested, and implementation details of planned features may be discussed. This is not the place for bug reports; those should be brought up in the [Issues](https://github.com/MisterGrumpyPants/Tower/issues) section of this Github page.  As content here becomes officially implemented, descriptions of it can be added to other pages, like [Gameplay](Gameplay), for players to view.  Devs should write their Github usernames after the title for features that they propose, and after comments that they make on others' features.  Features should be separated by horizontal rules, using h3 headers for the title.

Ideally, there will be enough time between comments that file conflicts won't be an issue.  Devs may prefer to use Skype or Google Hangouts or something for these discussions, but the whole idea is to make the entire game planning process public.  One day, Github users will not only be able to see how this game works by viewing its code, but they will also be able to see how the development process looked as it was happening!

Here is an example feature section:

***

### Format for menus ([Rabadash8820](https://github.com/Rabadash8820))
I think that menus should have a slightly transparent background, with opaque buttons.  I'm thinking everything could have a slight blueish color.  Thoughts?

- Not bad.  Maybe red though, not blue.  (MisterGrumpyPants)
- Idk, I really like the blueish.  (Rabadash8820)
- No, red.  (MisterGrumpyPants)
- No, blue!  (Rabdash8820)
- Red!  (MisterGrumpyPants)
- BLUE!!  (Rabadash8820)
- Let's just make the menus with a purple color scheme.  (SomeOtherUser99)
- That could work...  (MisterGrumpyPants)
- Yeah, sure.  (Rabadash8820)

***

All following feature sections are legit...

***

### Android Development Links ([Rabadash8820](https://github.com/Rabadash8820))

 Checklist for developing for Android with Unity (assuming 64-bit Windows development machine):
 * Unity 3D
 * Android SDK
 * Java SDK (JDK)
 * An Android device or two, with their associated drivers
 * An Android emulator

Here's a list of some good Android Emulators:  
[6 best Android emulators for PC](http://www.androidauthority.com/best-android-emulators-for-pc-655308/)

Here's the **official** breakdown of the percent of devices using certain Android versions, screen sizes/densities, and OpenGL versions  
[Dashboards | Android Developer](https://developer.android.com/about/dashboards/index.html#Screens)

Here's the **official** breakdown of Android versions, codenames, and API levels  
[Codenames, Tags, and Build Numbers](https://source.android.com/source/build-numbers.html)

***

### How players acquire shapes ([Rabadash8820](https://github.com/Rabadash8820))
So this is supposed to be a tower-building game.  And [MisterGrumpyPants](https://github.com/MisterGrumpyPants) said that the player will build the towers out of various geometric shapes (kind of like the game [Super Stacker 2](http://www.addictinggames.com/puzzle-games/superstacker2.jsp) on AddictingGames).  In Super Stacker 2, players start with a set of shapes that they must then build into a structure that is stable for a certain amount of time.  For this game, it seems like we want players to be continuously building upwards, as high as they can.  This benefits the player because the game can go on as long as they want, and each play through will be different; it benefits us because we don't have to keep making new levels to keep our audience interested.  But to make this work, players will need to acquire more shapes as the game goes on.  How can we implement this without making the game overly complicated?