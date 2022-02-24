# Overview
A template is a group of different [[eggs]] with different probabilities ("drop rates"). You can e.g. define a normal egg spawning with a probability of 95% and awarding the player with 1 point, and you can define a golden egg with a probability of 5% which awards the player with 10 points.

If you prepare the hiding in the editor, you bind a template to the spawnpoint (only the template, not the egg). When during a game an egg should spawn at this spawnpoints, the plugin selects a random egg from this template, respecting the egg's probability.

Templates are defined in the **templates.yml** file. This file contains an unordered list of templates, each identified by its section name. Inside of each template section you have unordered subsections containing an egg/probability mappings each. The subsection name is irrelevant.

# Mathematical calculation
You assign every egg a "probabiliy" value. The system builds the sum of all probabilities. This is 100%. Then the egg probability is divided by the sum to get the percent value of this individual egg.

Let's have an example: You have three eggs (egg1, egg2 and egg3) with a probability of 2, 4 and 6. Then the sum of all probabilities is 12. When the game must select an egg from this template, it's 17% egg1, 33% egg2 and 50% egg3.

# Parameters
## egg
    egg: (Name of an egg taken from eggs.yml)
Define an egg as the member of this template. See [[eggs]].

## probability
    probability: Integer
Define the probabilty for this egg.

# Example
The following example defines two templates. The first one has the three eggs from the example above, the 2nd one is a 100% drop rate for the "demo4" egg.

    template1:
        1:
            egg: demo1
            probability: 2
        2:
            egg: demo2
            probability: 4
        3:
            egg: demo3
            probability: 6
    template2:
        1:
            egg: demo4
            probability: 1
 