# Source: https://github.com/Superyoshi94/GoAniFire/blob/f52aba124ee898776df7b4c3636d3faa8e3bd5ad/README.md

[Superyoshi94](https://github.com/Superyoshi94) / **[GoAniFire](https://github.com/Superyoshi94/GoAniFire)** Public

- [Notifications](https://github.com/login?return_to=%2FSuperyoshi94%2FGoAniFire) You must be signed in to change notification settings
- [Fork 11](https://github.com/login?return_to=%2FSuperyoshi94%2FGoAniFire)
- [Star 1](https://github.com/login?return_to=%2FSuperyoshi94%2FGoAniFire)

 ## FilesExpand file tree

 f52aba1

/

# README.md

Copy path

Blame

More file actions

Blame

More file actions

## Latest commit

[![Superyoshi94](https://avatars.githubusercontent.com/u/82662993?v=4&size=40)](https://github.com/Superyoshi94) [Superyoshi94](https://github.com/Superyoshi94/GoAniFire/commits?author=Superyoshi94)

[Initial commit](https://github.com/Superyoshi94/GoAniFire/commit/f52aba124ee898776df7b4c3636d3faa8e3bd5ad)

Apr 16, 2021

[f52aba1](https://github.com/Superyoshi94/GoAniFire/commit/f52aba124ee898776df7b4c3636d3faa8e3bd5ad) · Apr 16, 2021

## History

[History](https://github.com/Superyoshi94/GoAniFire/commits/f52aba124ee898776df7b4c3636d3faa8e3bd5ad/README.md)

Open commit details

History

62 lines (53 loc) · 4.26 KB

## FilesExpand file tree

 f52aba1

/

# README.md

Copy path

Top

## File metadata and controls

- Preview

- Code

- Blame

62 lines (53 loc) · 4.26 KB

[Raw](https://github.com/Superyoshi94/GoAniFire/raw/f52aba124ee898776df7b4c3636d3faa8e3bd5ad/README.md)

Copy raw file

Download raw file

Outline

Edit and raw actions

# GoAnimate Wrapper

This is an API wrapper for GoAnimate's Legacy Video Maker, which had been retired on _19th December 2019, 03:10 UTC_. Unlike other services that attempt to sole the same problem, this project allows the LVM to access data peristence and is very portable. Please keep in mind that not all features designed to run on the original API work properly.

## How to Use

To access this service, install [Node.JS](https://nodejs.org/en/) then clone/download this project. Once done, unzip the folder, copy the path, and execute the following commands in your command prompt (where `{PATH}` is the folder path you copied):

```shell
cd "{PATH}\GoAnimate-Wrapper-master"
npm install
npm start
```

**When done, go to your web browser and navigate to `localhost`.**

## How To Change 'Heavy' or 'Kid' Outfits on the Character Creator

_Written verbatim by CaptainArgonut24, as of `2020-03-25`_

### Intro:

If your using the business friendly character creator and you want to change the outfits of the "heavy" and or the "kid", here is how you do it:

### Steps:

1. Make the character normally. It will allow you to do everything but change the outfits
2. Save it and go to the “\_SAVED” file and find the number where the character file is saved.
3. Download a xml editor and change the id’s of (GoHands,GoFeet,GoLower,GoUpper, GoBehindBody) to what you want it to be. Takes will some trial and error to get to what you want it to be. Use the video maker to view each update.
4. Change the colour in \[[https://www.google.com/search?q=hex+color&rlz=1C1CHBD\_enCA886CA886&oq=hex&aqs=chrome.1.69i57j69i59j0l6.3320j0j7&sourceid=chrome&ie=UTF-8\](hex](https://www.google.com/search?q=hex+color&rlz=1C1CHBD_enCA886CA886&oq=hex&aqs=chrome.1.69i57j69i59j0l6.3320j0j7&sourceid=chrome&ie=UTF-8](hex) code) in the colour area.

_Refer to the regular Business Guy CC for changing the id’s. Just change the 1 at the beginning to the number of the character. (Ex: change 1 to a 3 for heavy) might not be 100% exact but pretty close. Just going up 1 or down 1 until you find what you're looking for_

Example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<cc_char headdy="0" headdx="0" hyscale="1.4" hxscale="1.4" yscale="0.7" xscale="0.7">
<color r="ccSkinColor">0xE2C294</color>
<color r="ccEyeLib">0xBD8764</color>
<color r="ccMouthLip">0xA63636</color>
<color r="ccBackMajor">0x996600</color>
<color r="ccHairMajor">0x000000</color>
<color r="ccEyebrow">0x000000</color>
<color r="ccLowerMainA">0x080c52</color>
<color r="ccUpperMain">0x46946f</color>
<component yscale="1" xscale="1" rotation="0" offset="0" y="0" x="0" theme_id="business" component_id="heavy" type="bodyshape"/>
<component yscale="1" xscale="1" rotation="0" offset="0" y="0" x="0" theme_id="business" component_id="heavy" type="freeaction"/>
<component yscale="1" xscale="1" rotation="0" offset="0" y="0" x="0" theme_id="business" component_id="1012" type="faceshape" split="N"/>
<component yscale="1" xscale="1" rotation="0" offset="0" y="0" x="0" theme_id="business" component_id="1009" type="nose"/>
<component yscale="1" xscale="1" rotation="0" offset="0" y="0" x="0" theme_id="business" component_id="1040" type="hair"/>
<component yscale="1" xscale="1" rotation="0" offset="0" y="0" x="0" theme_id="business" component_id="1018" type="mouth"/>
<component yscale="1" xscale="1" rotation="0" offset="0" y="0" x="0" theme_id="business" component_id="1004" type="ear"/>
<component yscale="1" xscale="1" rotation="0" offset="0" y="0" x="0" theme_id="business" component_id="1003" type="eye" split="N"/>
<component yscale="1" xscale="1" rotation="0" offset="0" y="0" x="0" theme_id="business" component_id="1020" type="eyebrow" split="N"/>
<component yscale="1" xscale="1" rotation="0" offset="0" y="0" x="0" theme_id="business" component_id="1012" type="glasses" split="N"/>
<component yscale="1" xscale="1" rotation="0" offset="0" y="0" x="0" theme_id="business" component_id="1008" type="facedecoration" id="ID5161"/>
<component yscale="1" xscale="1" rotation="0" offset="0" y="0" x="0" theme_id="business" component_id="1035" type="facedecoration" split="N" id="ID8089"/>
<library theme_id="business" component_id="3001" type="GoHands"/>
<library theme_id="business" component_id="1001" type="GoBehindBody"/>
<library theme_id="business" component_id="3019" type="GoUpper"/>
<library theme_id="business" component_id="3046" type="GoLower"/>
<library theme_id="business" component_id="3002" type="GoFeet"/>
</cc_char>
```