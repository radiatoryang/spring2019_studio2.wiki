If your game has a lot of story text or NPC dialogue, you should probably use a narrative system. The system should have basic "scripting" functions (to define a variable, to give branching choices) and let you easily write stories. 

I'm just going to talk about two general purpose narrative systems that have been used on real Unity games, and are flexible enough for a visual novel or RPG or whatever you want.

For a more in-depth comparison, check out both of Katherine Neil's posts: [Authoring interactive narrative in Twine 2 vs Ink vs Yarn](https://medium.com/@haikus_by_KN/authoring-interactive-narrative-in-twine-2-vs-ink-a-quick-and-dirty-comparison-using-examples-e695eb4dfc3e) and [Twine 2 vs Ink vs Yarn Unity integration](https://medium.com/@haikus_by_KN/twine-2-vs-ink-a-quick-and-dirty-unity-integration-comparison-99fe1e4549d)

For an in-depth example, see [Robert's "Ropework" project template](https://github.com/radiatoryang/ropework) that uses Yarn Spinner to make a simple visual novel framework and implements custom functionality.

# COMPARISON

## Yarn Spinner
free open-source community-built system used for Night In The Woods https://github.com/thesecretlab/YarnSpinner

### Strengths of Yarn Spinner: it's simple
- good for RPGs and dialogue
- simple scripting file format, inspired by Twine
- Robert knows it pretty well and can help you do stuff with it
- very extensible, you can declare your own custom functions or override whatever you want

### Weaknesses of Yarn Spinner: it's too simple sometimes?
- no robust editor yet (but I'm working on it!)
- supports only simple variable types (int, float, string) and simple functions (if statements)
- can't do any in-line text replacement yet
- not the best for handling very text-heavy games (like interactive fiction)

## Ink
free open-source system actively maintained by Inkle Studios, used in 80 Days https://github.com/inkle/ink-unity-integration

### Strengths of Ink: it does a lot
- more like a programming language, supports list types
- easily supports in-line text modification
- robust Unity Editor debugger and testing tool, with lots of features
- very solid and stable, actively maintained by a game studio

### Weaknesses of Ink: it's too complicated sometimes?
- it's more separated from Unity than Yarn, more like a black box / its own virtual machine
- maybe too much functionality, overkill, more complicated than what you need sometimes
- syntax is more complicated than Yarn

***

# QUICKSTART

First, open a Unity project. For testing purposes, make a new project and DO NOT PUT THIS IN YOUR STUDIO2 PROJECT!

## Yarn
1. download and import the Yarn Spinner unitypackage https://github.com/thesecretlab/YarnSpinner/releases
2. download a Yarn editor tool
    - original Yarn editor (standalone): https://github.com/InfiniteAmmoInc/Yarn
    - Merino (built into Unity editor): https://github.com/radiatoryang/merino
3. in Unity, open and test ``Assets\YarnSpinner\Examples\YarnSpinnerBasicExample.unity`` demo scene
4. in Yarn editor or text editor, edit ``Assets\YarnSpinner\Examples\DemoAssets\SimpleExampleScript.yarn.txt`` script file

## Ink
1. download and import the Ink-Unity integration unitypackage https://github.com/inkle/ink-unity-integration/releases
2. download the "Inky" editor tool  https://github.com/inkle/inky/releases
3. in Unity, open and test ``Assets\Plugins\Ink\Example\Example.unity`` demo scene
4. in Inky or text editor, edit ``Assets\Plugins\Ink\Example\Ink\story.ink`` script file
