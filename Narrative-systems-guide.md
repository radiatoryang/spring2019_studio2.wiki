If your game has a lot of story text or NPC dialogue, you should probably use a narrative system. The system should have basic "scripting" functions (to define a variable, to give branching choices) and let you write easily. I'm just going to talk about two general purpose narrative systems that have been used on real Unity games, and are flexible enough for a visual novel or RPG or whatever you want.

For a more in-depth comparison, check out both of Katherine Neil's posts: [Authoring interactive narrative in Twine 2 vs Ink vs Yarn](https://medium.com/@haikus_by_KN/authoring-interactive-narrative-in-twine-2-vs-ink-a-quick-and-dirty-comparison-using-examples-e695eb4dfc3e) and [Twine 2 vs Ink vs Yarn Unity integration](https://medium.com/@haikus_by_KN/twine-2-vs-ink-a-quick-and-dirty-unity-integration-comparison-99fe1e4549d)

# YARN
free open-source community-built system used for Night In The Woods

## Strengths of Yarn
- simple, lightweight
- good for RPGs
- simple scripting file format, compile is all internal
- Robert knows it pretty well and can help you do stuff with it
- very extensible, you can declare your own custom functions or override whatever you want

## Weaknesses of Yarn
- no robust editor yet (but I'm working on it)
- supports only simple variable types (int, float, string) and simple functions (if statements)
- can't do any in-line text replacement yet
- not the best for handling very text-heavy games (like interactive fiction)

# INK
free open-source system actively maintained by Inkle Studios

## Strengths of Ink
- more like a programming language, supports lists and can support in-line text modification

## Weaknesses of Ink
- script files must be compiled; so using the external editor is a must, editing in Rider or VS is impossible

