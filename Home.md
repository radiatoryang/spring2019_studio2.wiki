## last days of class
- May 2: work day, check-in, optional intro to shaders mini-lesson
- May 7: work day, check-in, panic time
- May 9: last day of class... playtest, debrief, potluck
    - (optional) bring some snacks, treats, or non-alcoholic beverages to share in class

## final deliverable: game page or portfolio page, due May 16
- one per group
- either an online itch.io page / public webpage, or a PDF mockup from Google Docs, etc
    - itch.io page can be password protected or unlisted, if you want
- must include the following:
	- 2+ hi-resolution screenshots (1080p+) _(in Unity use [ScreenCapture.CaptureScreenshot](https://docs.unity3d.com/ScriptReference/ScreenCapture.CaptureScreenshot.html) or [Instant Screenshot](https://assetstore.unity.com/packages/tools/instant-screenshot-24122 ))_
	- short video (2-5 minutes) youtube embed or link (use OBS to record gameplay footage)
	- text description (what is the game; what do we do in it; who made it)
	- upload windows and OSX .zip builds
- paste link (or upload PDF) to ```#finaldeliverable``` in the Studio 2 Slack

***

## CALENDAR
| Week              | Groups presenting milestone demos                                                  | Optional lesson |
|-------------------|------------------------------------------------------------------------------------|--------|
| 9 (Apr 4 Thurs)       | DialADemon, UndergroundAnimals, CodeHousewife                            | (canceled) |
| 10 (Apr 9) (No class on Apr 11) | CoopStealth, DoubleRachel, RadicallySoft, SCFighting, ForestNight   | none   |
| 11 (Apr 16 Tues)    | Laure                                        | GameFeel + Coroutines |
| 12 (Apr 23 Tues)    | DoubleRachel, DialADemon, SCFighting, ForestNight, CodeHousewife, UndergroundAnimals  | (canceled)   |
| 13 (Apr 30 Tues) | Laure, CoopStealth, RadicallySoft, CodeHouseWife                                | IntroToShaders |
| 14 (May 9 Thurs)      | EVERYONE                                                                           | none   |

***
***

# WEEK 8 AGENDA
## milestones this week?
- we'll start setting up milestones, and make a calendar on the wiki
- for each milestone, your group must do a short demo to show the class / get feedback
## do your group standup + work on your projects!
## what mini-lesson do you want on Thursday? 
	- proc gen (instantiation, game manager, for() loops)
	- game feel (lerps, animation curves, coroutines, screen shake)
	- make an FPS from scratch (code our own mouse look, character controller, raycast shooting)
	- intro to shaders (make a simple water effect)

***
***

# WEEK 7 AGENDA

## Tuesday, March 12: "proof of concept" greenlight presentations
- show us your prototyping process and results
- based on your prototypes, revise your game concept
- for the rest of the semester, plan 2+ milestones to present
    - for each milestone, your group will demo your build in front of the class and talk about it

## Thursday, March 14: last work day before GDC and Spring Break
- do a standup, delegate tasks for the next 1-2 weeks (a **"sprint"**), iterate toward your next milestone
- paste a link to your taskboard or planning document in your Studio2 slack channel so I can check your sprint plan
- mini-lecture, intro to mecanim / intro to humanoid 3D animation stuff... resources:
    - free Maya for students with @nyu.edu email: https://www.autodesk.com/education/free-software/maya
    - free mocap animations: (need Adobe account) https://www.mixamo.com

***

# WEEK 6 AGENDA + TASKS (3/5, 3/7)

## Tuesday, March 5th: prototype #3 check-in
- do a stand-up; coordinate whatever you need to playtest your prototype build

## Thursday, March 7th: wrap-up prototyping, start working on "proof of concept" greenlight presentation
did we still want a narrative systems / dialogue system primer or no?

~7 minutes / 10 slides maximum, **upload PDF to your team's Slack channel by March 12th**, try to address:
- remind us of your creative challenge
- for each prototype: what did you make, what was the core question, and what was the result / feedback?
- now that you have prototyped, pitch us your game concept again, and be more specific: what is the core game loop, show us a screenshot mockup
- plan the rest of the semester: define at least 2 major milestones over the rest of the semester
     - "milestone": which game systems will work, how finalized are the assets? what won't work / what won't be implemented yet? which parts are you prioritizing? what day or week will it be ready? (in the industry, you often get paid based on meeting milestones)

***
***

# WEEK 5 AGENDA + TASKS (2/26)

## Tues, Feb 26: prototype #2 check-in
- do a stand-up; coordinate whatever you need to playtest your prototype build

## Thurs, Feb 28: work on prototype #3
- optional 60 minute lesson: raycasting primer in Unity, three common use cases: grounded-check, LoS / AI steering, mouse-based raycasting via painting
- next week, March 5: show prototype #3

***
***

# WEEK 4 AGENDA + TASKS (2/19, 2/21)

## Tues, Feb 19: prototype check-in
- do a stand-up, focusing on what you need to do to get your prototype #1 build ready for today
- check-in: how did prototype #1 go? let's test
- also, feel free to ask classmates for feedback on prototypes too (but it's so early that I won't force you to do presentations)

## Thurs, Feb 21: work time + group collab stuff
- we'll go over GitHub group collaboration stuff, specifically branching / pull requests / merging
- check-in: how is prototype #2 going?
- (narrative framework primer lesson will be pushed to next week? or replaced with raycasting primer? what do we want?)

***
***

# WEEK 3 AGENDA + TASKS (due Feb 19)

## Tues, Feb 12: setup your GitHub stuff and begin prototyping
- check-in with prototype plans
- everyone should read through / complete the SourceTree lab / tutorial
- work on your prototypes
- if you want / need help, come to the classroom at 4:30pm

## Thurs, Feb 14:
- start doing **"standups"**, every Tuesday and Thursday
    1. everyone stand up in an open area (unless you are physically unable to stand up), DO NOT SIT DOWN UNTIL THE MEETING IS OVER
    2. designate a "conch" object -- if you are holding the conch, you are the speaker, it is your turn to talk
    3. go around and take turns to talk:
        1. what were you supposed to work on? _("I was supposed to build level 2 and level 3")_
        2. what did you actually do? _("but I was very busy, I could only make level 2, sorry")_
        3. were you blocked by anything? _("for level 2, I needed tree sprites and bird NPCs")_
        4. what needs to happen next? _("but what if level 2 uses the castle graphics instead? should I do that?")_
- maintain an online **taskboard / kanban board** with 3+ columns
    - column 1: "to-do", these are all the tasks you have to do, eventually
    - column 2: "in progress", when you're working on it then put your name on it
    - column 3: "done", put your card in this column when you're done
    - you can use [GitHub Projects](https://help.github.com/articles/about-project-boards/) or [Trello](https://trello.com/en-US/tour) for this
    - link to it in your studio2 Slack channel.

## next week, due Feb 19: HAVE A PROTOTYPE READY!
- Robert and TAs will check-in and look at your prototype
- we will talk about more complicated GitHub stuff (e.g. pull requests, merging) next week

## btw, ASK US FOR HELP!
- Stephen: design and collaboration help
- Laurenz: Unity / Maya / SourceTree help
- Robert: any help

***
***

# WEEK 2 AGENDA + TASKS (due Feb 12)

## Tues, Feb 5: game seed presentations
- take notes on feedback and reactions
- it's ok to modify game seeds later, especially in response to feedback

## Thurs, Feb 7: lab time
- OPTIONAL mini-lesson: Unity primer / basics / review (~45 minutes... bring your laptop, be ready to code)
     - make some simple text games with keyboard input + UI Text
     - make a simple 3D game with collectibles
     - (again, this is an optional technical lesson)
- decide which game seed you want to prototype... if there are any big changes, then WRITE IT DOWN and AGREE ON IT
- work time, come up with an "exploratory prototyping plan" (see below)

## due next Tuesday, Feb 12:
- read ["What Do Prototypes Prototype"](https://pdfs.semanticscholar.org/30bc/6125fab9d9b2d5854223aeea7900a218f149.pdf), a _very influential_ design paper from Apple in 1997
- upload an "exploratory prototype plan" document to Slack:
     - summarize your game seed in 1 sentence
     - generate 5+ **exploring questions** to breakdown that game seed _(examples: "How do we make jumping feel dangerous?" / "What is a good crafting system UI?" / "How do we make something feel like a romantic comedy?" / "How do we make NPC dialogue feel good to use?" / "How do we send input from an Arduino via soft circuits?")_
     - for each question, describe an **exploratory prototype** to try to to answer that question _(examples: "Our jumping prototype will prioritize game feel: with working player character, camera system, FX, and a test level"... "Our jumping prototype will prioritize procedural generation: with proc gen levels, spooky level tiles, basic player character"... etc.)_
          - based on the reading ("What Do Prototypes Prototype"), what category of prototype is this?
          - for each prototype, everyone should have a task OR pair-up on the task (experienced coder + less-experienced coder?) 
          - define: how will you know if the prototype worked? what are the criteria for success?
          - scope for ~1 week per prototype
     - as a group, rank the prototype ideas in terms of priority... discuss which questions are most important? what to tackle first?
          - each group should attempt 2-3 prototypes over the next 2-3 weeks
          - for now, you do not have to present these exploratory prototypes to class... you just have to show it to your group + Robert and TAs
     - Robert and TAs will check-in with each group during second half of Thursday lab
     - Producers: **upload the prototype plan to your Slack channel before class on Tuesday, Feb 12**

## next week:
- we will work in Unity
- group management techniques
- review Git version control practices

***
***

# WEEK 1 TASKS, due Feb 5

## do this ASAP
for each group:
- make a Slack channel and invite me, Stephen, and Laurenz to it too

each group needs a document (or write this in the Slack channel)
- agree on **"ground rules" / "group values"**, 3-5 principles... (what you care about / how you agree to talk to each other)... some examples:
     - "Step Up / Step Back"... if you talk a lot, talk less -- if you talk less, then talk more
     - "Take A Risk"... we should experiment and take design risks
     - "Respect Our Differences"... we are all different, and when we disagree, we should remember to respect each other
     - "Story Always Wins"... our design should always prioritize what would make for a better story
     - "Graphics"... our design should prioritize graphics above other elements
     - "Always Communicate"... don't work on anything without telling anyone
     - "Practice Professionalism"... we all want industry jobs, so let's do things as industry-like as possible
- each person should have a **"learning goal"** -- what skill do you want to practice and learn, even if you're not good at it right now?
- designate a **"producer"** for the next 6 weeks... this person will lead on coordination and check-ins

## on Thursday, Jan 31:
- we will review the different creative challenges
- we will review what each working group is thinking about
- for weeks 1-3, it is OK to move around to different groups

## on Tuesday, Feb 5: each group gives "game seed" presentations
- if your creative challenge was a "question", then your game seed is a possible "answer"
- each group should have **2-3 different game seed pitches**
- each game seed: very short (~3 minute) pitch presentation
     - don't focus on specific systems or details
     - instead, focus on intended experience / high-level design goals, help us imagine it
     - you could also make mood boards, or cite other games and examples