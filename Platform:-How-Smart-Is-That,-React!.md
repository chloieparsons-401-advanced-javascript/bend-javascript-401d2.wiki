# Platform: Great for Shoes and Even More Awesome With React Native

Now I do love me some platforms. My favorite ones were my Frankenstein-esque platform slides from Hot Topic. I loved that store! Anyhow, I digress, but a vertically challenge girl like me does love her some platforms!

React Native takes platforms to a whole new level (and probably safer heights too). React Native contains the platform module and what that sweet module does is goes and detects the platform in which the app is running. If you need to toss a little platform-specific code into your code base, then use the platform module. I was not quite kidding about safer heights - this option is to only be used when ONLY small parts of a component are platform-specific. Catch the double only in that last sentence? It means no joke - only small parts. 

For example, I wrote some sweet code for an Android device but I need to take into consideration by much-loved friend iOS. To do that I would do something like this: 

```
import { Platform, Stylesheet } from 'react-native';

const styles = Stylesheet.create({
  height: Platform.OS === 'ios' ? 200 : 100,
});
```

Now, if I have an object that contains the above mentioned ```Platform.OS``` as keys, then the ```Platform.select``` method returns the value for the platform I am currently running on. It would only be fair to provide a visual of this, so here we go:

```
import { Platform, Stylesheet } from 'react-native';

const styles = Stylesheet.create({
  container: {
    flex: 1;
    ...Platform.select({
      ios: {
        backgroundColor: "red",
      },
      android: {
        backgroundColor: "blue",
      },
    }),
   },
});
```
To be clear, in case reading code is a new thing to you, what this does is set ```flex: 1``` for both iOS and Android. However, the background color for iOS is a red yet background color for Android is blue. 

This is all so totally freakin' awesome, but to take it one step further we can tell, actually TELL, the platform module to go seek out and detect a version of Android or iOS. Check this out for Android:

```
import {Platform} from 'react-native';

if (Platform.Version === 25) {
  console.log('Running on Grit with a booster of Determination!');
}
```
and then for iOS:

```
import {Platform} from 'react-native';

const majorVersionIOS = parseInt(Platform.Version, 10);
if (majorVersionIOS <= 9) {
  console.log('Another trip around the sun and I've only just begun');
}

```

Does React ever stop delighting our developer, designer souls? I surely think not! 