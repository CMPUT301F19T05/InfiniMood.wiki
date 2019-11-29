![Logo](https://raw.githubusercontent.com/CMPUT301F19T05/InfiniMood/master/img/logo.png)

Welcome to the InfiniMood wiki!

## Meet the Team

taekun (@luketk97)

jzong (@jonong1)

jnrizvi (@jnrizvi)

haiyang3 (@jspenguin2017)

wfenton (@willfenton)

beckingh (@Tyler123231)

## Project Part 2

[Product Backlog](https://github.com/CMPUT301F19T05/InfiniMood/wiki/Product-Backlog)

[UI Mockup](https://github.com/CMPUT301F19T05/InfiniMood/wiki/UI-Mockup)

[UI Storyboard](https://github.com/CMPUT301F19T05/InfiniMood/wiki/UI-Storyboard)

[Object-Oriented Analysis and Diagrams](https://github.com/CMPUT301F19T05/InfiniMood/wiki/Object-Oriented-Analysis-and-Diagrams)

[Glossary and Information Sources](https://github.com/CMPUT301F19T05/InfiniMood/wiki/Glossary-and-Information-Sources)

## Project Part 3

[Sprint Planning](https://github.com/CMPUT301F19T05/InfiniMood/wiki/Sprint-Planning)

## Project Part 4

[Known Issues](https://github.com/CMPUT301F19T05/InfiniMood/wiki/Known-Issues)

## Building

1. Clone this repository
1. Create a Firebase project
1. Download `google-services.json` to `/src/app`
1. Setup authentication and Firestore, Firestore rules can be found [here](https://github.com/CMPUT301F19T05/InfiniMood/blob/master/etc/firestore-rules.txt)
1. Create `keys.xml` as instructed below and put it inside `/src/app/src/main/res/values`
1. Open `/src` in Android Studio and build

#### `keys.xml`

Replace `YOUR_GOOGLE_MAP_API_KEY` with your Google Map API key. You can create a key in your [Google API Console](https://console.developers.google.com/).

```XML
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="map_key" translatable="false">YOUR_GOOGLE_MAP_API_KEY</string>
</resources>
```

## Building for Team Members

1. Clone this repository
1. Download `secrets.zip` from Slack pinned message or email
1. Put downloaded `secrets.zip` into the repository root
1. Go to the repository root and run `unzip -o ./secrets.zip`
1. If you need to access Firebase console, copy your own `google-services.json` to `/src/app`
1. Open `/src` in Android Studio and build

## Android Support

Only Android 6 and above (SDK 23) will be supported. SDK 23 is required for time picker.

## License

This project is licensed under GNU GPL version 3 or later. For the list of open source components used by this project, please refer to the [Information Sources](https://github.com/CMPUT301F19T05/InfiniMood/wiki/Glossary-and-Information-Sources#information-sources) page. 
