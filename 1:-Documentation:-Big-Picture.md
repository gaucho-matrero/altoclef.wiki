Here we will document big picture ideas on how the bot works. Probably best to skim this through before designing any tasks.

Here's how the bot works:

A bot can run one task at a time, but tasks can be split up into smaller subtasks. By splitting up tasks into smaller subtasks that can run on their own, the bot can do really complex things.

# How the Bot Accomplishes a Task

Let's go with a human analogy. If you want to drink some water you need to first make sure to obtain a glass of water and then drink.
If you don't have a glass of water you should get one. Let's describe it as such:

- Drinking Water: _Do you have a glass of water?_
  - Yes: **Drink the water**
  - No: **Get a glass of water**

This is fine and dandy, but let's specify what "Get a glass of water" means.

- Drinking Water: _Do you have a glass of water?_
  - Yes: **Drink the water**
  - No: _Do we have a glass?_
    - Yes: **Find a tap or filter and fill it up with water**
    - No: **Get a glass**

We can keep going.

- Drinking Water: _Do you have a glass of water?_
  - Yes: _Is there water in your mouth?_
    - Yes: **Gulp**
    - No: **Open mouth and raise water glass to mouth**
  - No: _Do we have a glass?_
    - Yes: _Is the glass below a faucet?_
      - Yes: **turn on the faucet**
      - No: **Locate nearest faucet and place cup below**
    - No: _Are you looking inside a cabinet with a glass inside of it?_
      - Yes: **Grab the glass**
      - No: **Open a cabinet that hasn't been searched yet**

Note that we can keep adding and adding and expanding this description of what it means to "Drink water". This system isn't exactly the cleanest to read since each part isn't named, but it's basically what the bot is doing underneath the hood.

# How the Bot Gets a Stone Pickaxe and Diamonds

_This and the survival part are fully covered [in my video explaining the bot, starting at 6:27](https://youtu.be/q5OmcinQ2ck?t=387)._

![](https://miro.medium.com/max/665/1*T-wgHY4jrnHEEWiTCk9rGA.jpeg)

We start at the top and move down, then left to right (although right-to-left or any order in between each level works fine too). Every frame, the bot checks if a resource is acquired and traverses down the first branch that is not fulfilled. For instance, if at whatever point the bot is trying to get a stone pickaxe and it has 3 cobblestone in its inventory, it will skip the left most branch (with the wood pick) and move on to another resource (like the crafting table or 2 sticks).

Let's say the bot starts running this task and it already has 3 cobblestone. It will ignore the branch that starts with 3 cobblestone, and just focus on getting a crafting table and two sticks.

This idea can be improved just a bit though, since we can see a lot of repetition here. Planks, sticks, and the crafting table repeat multiple times, which is repetitive and overly descriptive. If you’re a programmer, you probably know where this is going.

![](https://miro.medium.com/max/875/1*J-0Z80QN5qpyOzC6MlvuFA.jpeg)

(Some diagram explanations: On the left side of the cobblestone is a wooden pick, indicating that a wood pickaxe is needed before mining the stone. For each pickaxe, a crafting table represents the need for a crafting table placed down somewhere nearby.)

This diagram represents the same exact tree as above, but with some improvements. For one, resources only need to be defined once and they can then be re-used. This is just like creating a function in programming, it makes it easier to design larger programs and also keeps the code clean.

Thanks to the power of abstraction, we can extend this to collecting diamonds. Here’s what a diamond collection tree looks like:

![](https://miro.medium.com/max/845/1*YtEUygfpeOJCdV41UI1-uQ.jpeg)

(Here we also have a small furnace icon near the iron ingot resource, indicating that iron ore needs to be smelted in a nearby furnace to get the ingot)

Notice that we only added three extra trees here to get to diamond. However, if we stuck with the “full tree” approach we would create quite a massive single tree.

# How the Bot Survives

If we simply accomplish stuff with a tree, this works on Peaceful difficulty but fails everywhere else. The bot needs to adapt dynamically to the environment, particularly to mobs and health+hunger.

So what the bot does is it splits what it can do into different groups, or "Task Chains" as I like to call them. The default task chain is the "User Chain", which does whatever the user tells the bot to do (ex. mine diamonds). There also is a "Mob Defense Chain" and a "Food Chain". At every frame, each chain assigns itself a score of how "important" it is. For the User Chain, the value is always 50. For the Mob Defense Chain, the value is usually 0. But when in danger, say, a creeper is about to blow up or a blaze fireball is about to hit the player, the Mob Defense Chain assigns a higher priority (say, 100). This means the Mob Defense Chain has priority over the default User Chain, and the bot will "pause" the user chain to execute the Mob Defense Chain until its priority drops back down to 0.

![](https://miro.medium.com/max/801/1*W35cX3ERMZ3FrKYU07r1WQ.jpeg)

With this system the bot can juggle survival and getting stuff done. Not the best solution, but it works.


# "Things Can Go Wrong" Mentality

It's important to remember that bots are pretty stupid. Like computers, they will do exactly what you TELL them to do, not what you WANT them to do.

Let's say we want to program a bot to build a bridge. Let's plan out how this may look like:

```
if the bot doesn't have building materials:
    Collect cobblestone
otherwise:
    For each part of the bridge:
        If it's not built yet:
            Place a block of cobblestone there.
    Each part of the bridge has been built, we're done!
```

This may look fine and dandy.

But it's not.

I'll tell you exactly what will go wrong.

The bot will run out of building materials while building the bridge. It will then try to collect cobblestone. The bridge is made out of cobblestone.

You see where this is going.

Even if the bot does have building materials, it still can try to break the bridge as it navigates up to it, who knows what path baritone can pick to get up there.

In this situation I have a system to pass a [Predicate](https://www.javainterviewpoint.com/java-predicate-example/) that can tell Baritone to NOT mine/break a block. But there are lots of situations like this that may cause the bot to get stuck or mess up.

Most of the issues boil down to one of two things:
1) Baritone breaks/places a block somewhere where it shouldn't
2) The bot thinks an item is important at one point, but stops caring about it later, throwing the item away/crafting/smelting the item away.

Number 2 is especially annoying, but thankfully this mostly happens with item crafting/collection, and that's handled automatically with [TaskCatalogue](https://github.com/adrisj7-AltoClef/altoclef/blob/main/src/main/java/adris/altoclef/TaskCatalogue.java) and tasks like [CraftInTableTask](https://github.com/adrisj7-AltoClef/altoclef/blob/main/src/main/java/adris/altoclef/tasks/CraftInTableTask.java).

On the other end, even if you fix the problem you also gotta consider if your fix is too restrictive. Particularly with preventing Baritone from mining or placing. The bot may get stuck because it can't dig itself out of a room or pillar or whatever, so try to only restrict breaking/placing if you need to.

Not every single one of these issues can be solved or even discovered, but a good 99.9% of them can be found by testing your task a few times and trying to break the bot (give it less/more items, put it in specific situations that might break it, etc.)