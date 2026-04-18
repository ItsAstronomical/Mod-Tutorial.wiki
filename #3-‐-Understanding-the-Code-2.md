To begin editing our Code 2, we're going to head to [StrawberryMaster's TCT Mod Tool](https://strawberrymaster.github.io/tct-mod-tool/). 

We'll start by turning autosave on, and then scrolling down to find "Choose a Template" and select the one of your choice (so, in our case, 2000 Bush/Cheney). In addition, we'll have our text editor (my choice is Visual Studio Code) open, and a file for our Code 2 saved. 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/d01d3a90-a985-44de-af7e-2fb9aeb8fdb9"/>

A couple of small tips for Jet's Code 2 Tool, so that you know.
* Don't ever leave a field blank - like Question text, etc. This will break your file.
* As useful as autosave is, backing up frequently is important. Maybe even back up your files to a GitHub repository or Google Drive.
* If, for some reason, the site does not load, don't clear your cookies yet! Your code might be salvageable. Go to your browser's Inspect Element, then "Application", then look for "Local storage". You should see something for jetsimon.com. Clicking on that reveals two tables. The one named "autosave" should have your code. Then, click on "edit" to access it, and use keyboard controls to copy it. 
   * With that said, this usually happens if your code has some kind of error. Check it out in a text editor, especially one that can detect syntax errors. Make sure your language is set to JavaScript.

When you want to back things up, make sure to click "Copy To Clipboard" in the top left, and replace the contents of your previous Code 2 file with your current build. On Windows, you can do this with Ctrl-A to select all, and then Ctrl-V to paste in the new content.

<img src="https://github.com/ItsAstronomical/Mod-Tutorial/blob/main/assets/code.png?raw=true" width="800">

This is what your code should roughly look like when ranges are collapsed. But what do each of these rows and their different variables mean? Most are self-explanatory, but still...

## Global Variables
* "model" sets what type of data it is. There's no need to edit this.
* "pk", aka Primary Key is essentially like an ID. A PK has to be unique on each row, so two campaign_trail.question entries can't share a pk of 7, but a campaign_trail.question and campaign_trail.answer entry can both share a PK of 7. Generally no need to edit this outside of specific circumstances.

## campaignTrail_temp.questions_json

As expected, this is your list of Questions. The engine pulls from the list, and the game keeps going until it reaches the question_count set in Code 1. If you plan on doing CYOA, that means questions that you don't want appearing by default will end up at the end of your question list. If you wish to reorder the questions, you'll have to do so manually in a text editor and then reimport the updated file onto the site.

### questions_json variables
* ***"priority"*** appears to have been a feature from the original site that did not carry over to New Campaign Trail. Appears to have impacted the question order.
* ***"description"*** is the text that will appear on the question
* ***"likelihood"*** is another feature that was not ported over. This one seemingly affected the likelihood of certain questions appearing, as many of the scenarios used random questions similar to the "Bunnyhop" feature.

```js
    {
        "model": "campaign_trail.question",
        "pk": 334,
        "fields": {
            "priority": 0,
            "description": "Let's take a brief step back. As President-elect, due to take office shortly, you'll be the successor to President Roosevelt after beating William Jennings Bryan by a smashing margin in the 1908 election. The outgoing President is eager to hammer out who in his cabinet will stay in your administration, and is hoping that much of the cabinet will stay in place. Do you have any specifics to such an agreement?",
            "likelihood": 1
        }
    },
```

## campaignTrail_temp.answers_json

This lists all the answers. Unlike questions, answers don't need to be in a specific order in the code.

### answers_json variables
* ***"question"*** sets which question the answer is for. It's based on the PK of the question. 
* ***description*** is the text that will appear on the answer.

```js
    {
        "model": "campaign_trail.answer",
        "pk": 1653,
        "fields": {
            "question": 252,
            "description": "The radicalism of the progressive era must be balanced, and, to a degree, tamed. I hope to appoint a variety of judges that shall uphold our great Constitution. I am eager to see someone like Edward Douglass White as our Chief Justice."
        }
    },
```

## campaignTrail_temp.state_json

This is a list of all the states in the code. Creating a custom map will be featured in a future section of the mod.

### state_json variables
* ***"name"*** is the name of the state.
* ***"abbr"*** is the abbreviation that the state uses in whatever map is being used. If you're using the default map, don't change this!
* ***"electoral_votes"*** is the number of electoral votes the state gets.
* ***"popular_votes"*** is the total number of votes that will be cast by the state.
* ***"poll_closing_time"*** determines the earliest the game can spit out results for certain states on election night. Keep in mind that you don't necessarily need to change this for swing states, as the engine will wait to release the state's numbers until later based on the margin. 
* ***"winner_take_all_flg"*** determines if the state will give all of its electoral votes to the national winner, or if it will be divided up proportionally. Note that this might not work well as a simulation of Maine or Nebraska's current Congressional District laws. In that case, make each CD into its own states.
* ***"election"*** is the election the state appears for. This **HAS** to be the same as the election loaded in your Code 1.

```js
    {
        "model": "campaign_trail.state",
        "pk": 134,
        "fields": {
            "name": "Pennsylvania",
            "abbr": "PA",
            "electoral_votes": 38,
            "popular_votes": 1217736,
            "poll_closing_time": 120,
            "winner_take_all_flg": 1,
            "election": 4
        }
    },
```

## campaignTrail_temp.issues_json

This is the list of issues in the mod. Generally, you'll need only 5, but there isn't a limit other than the list of issues clipping off the screen. 

### issues_json variables
* ***"name"*** is the name of the issue.
* ***"stance_X"*** is the name of the different stances. 
   * You can also set ***"stance_desc_X"*** to add stance descriptions. This can be seen below, with *X* being the number. 
   * In Dan Bryan's scenarios, Stances 1-3, which are closer to the negative scores, are for more conservative stances, while Stances 5-7, usually positive issue scores, are for more liberal stances.
* ***"election"*** is the election the issue appears. As stated again, this **HAS** to be the same as the election loaded in your Code 1.

```js
"model": "campaign_trail.issue",
        "pk": 11,
        "fields": {
            "name": "Economics",
            "description": "Candidates such as Roosevelt and Wilson are running on progressive platforms based around 'New Nationalism' and 'New Freedoms' respectively. ",
            "stance_1": "Very Progressive",
            "stance_desc_1": "Likely has a large labor movement. Supports the eight-hour workday and the breakup of monopolies.",
            "stance_2": "Somewhat Progressive",
            "stance_desc_2": "Supports the eight-hour workday and the breakup of monopolies.",
            "stance_3": "Leans Progressive",
            "stance_desc_3": "Supports labor reform and business reform.",
            "stance_4": "Moderate",
            "stance_desc_4": "Believes in some reform, but also unsure about New Freedom and New Nationalism.",
            "stance_5": "Somewhat Conservative",
            "stance_desc_5": "Is uneasy about the wave of progressivism. Believes change should happen more naturally.",
            "stance_6": "Conservative",
            "stance_desc_6": "Opposed to reforms and sees them as threats to the free market. ",
            "stance_7": "Very Conservative",
            "stance_desc_7": "Strongly opposed to New Nationalism and New Freedoms, decrying them as socialism.",
            "election": 4
        }
```

## campaignTrail_temp.state_issue_score_json

State_issue_score_json sets all of the issue scores that a state has. It's my understanding that a state needs to set scores for all existing issues, or else the mod will not load.

### state_issue_score_json variables
* ***"state"*** is the PK of the state you're making an issue stance for.
* ***"issue"*** is the PK of the issue you're giving a state an issue stance for.
* ***"state_issue_score"*** is a numeric value that sets the state's issue stance. Scoring ranges from -1.0 to 1.0
   * The closer a state is to -1.0 in campaignTrail_temp.state_issue_score_json, the closer they are to stance 1. Likewise, the closer they are to 1, the closer they are to stance 7. Depending on your mod, you may keep most, some, or perhaps none of these issue scores. 
* ***"weight"*** is how important the issue is to said state and how much causing an effect on said issue will swing their state.
   * For example, in 1948, the southern states are all considered 'Segregationist' on the issue of Civil Rights. Alabama's score is -0.9, with a weight of 5. However, while Georgia's score is -0.85, the issue only weighs 2 there. This, mixed with Truman having a much better state multiplier in Georgia, means that he does much better than Thurmond in Georgia compared to Alabama, and that focusing on Civil Rights will not cause Georgia to move away as much as Alabama (if the state wasn't already leaning heavily towards Thurmond by the start).

```js
    {
        "model": "campaign_trail.state_issue_score",
        "pk": 481,
        "fields": {
            "state": 97,
            "issue": 11,
            "state_issue_score": -0.7,
            "weight": 0.5
        }
    },
```

## campaignTrail_temp.candidate_issue_score_json and running_mate_issue_score_json

Similar to state_issue_score_json, candidate_issue_score_json, and running_mate_issue_score_json set all of the issue scores that a candidate and their running mate have.

### candidate_issue_score_json variables
* ***"candidate"*** is the PK of the candidate you're making an issue stance for.
* ***"issue"*** is the PK of the issue you're giving a candidate an issue stance for.
* ***"issue_score"*** is a numeric value that sets the candidate's issue stance. Yet again, scoring ranges from -1.0 to 1.0.

```js
        "model": "campaign_trail.candidate_issue_score",
        "pk": 211,
        "fields": {
            "candidate": 62,
            "issue": 11,
            "issue_score": -0.75
        }
```

## campaignTrail_temp.candidate_state_multiplier_json

candidate_state_multiplier_json, along with other variables, calculates the polling your candidate will have. Other variables at play include your candidate_issue_score_json numbers and the state's state_issue_score_json. There unfortunately isn't an exact science, but thankfully, Jet's tool includes a way to view the polling estimate within the tool itself. Check the top-right corner, and toy around with it.

### candidate_state_multiplier_json variables
* ***"candidate"*** is the PK of the candidate you're setting their margin for within a state.
* ***"state"*** is the PK of the state you're setting the candidate's margin for.
* ***"state_multiplier"*** is a numeric value that sets the candidate's support. Added up with other variables, you get your polling.

```js
        "model": "campaign_trail.candidate_state_multiplier",
        "pk": 676,
        "fields": {
            "candidate": 77,
            "state": 181,
            "state_multiplier": 1
        }
```

## campaignTrail_temp.answer_score_global_json

answer_score_global_json is the first of three types of answer effects that the game uses. These apply globally to all states.

### answer_score_global_json variables
* ***"answer"*** is the PK of the answer you're giving effects to.
* ***"candidate"*** is the PK of the candidate you are playing as. Otherwise, the answer effect will not do anything.
* ***"affected_candidate"*** is the PK of the candidate who will be affected.
* ***"global_multiplier"*** is a numeric value that changes the affected_candidate's polling numbers. Generally, the number should strive to be ~1% of the average value of the state_multipliers. So if candidates A and B have 1 and 1.2 state multipliers, for example, 0.02 should give a ~1% boost in the polls nationally, RNG and other factors notwithstanding.

```js
        "model": "campaign_trail.answer_score_global",
        "pk": 995,
        "fields": {
            "answer": 3310,
            "candidate": 77,
            "affected_candidate": 77,
            "global_multiplier": 0.02
        }
```

## campaignTrail_temp.answer_score_issue_json

answer_score_issue_json is the second of three types of answer effects. These apply globally, but are based on the answer's issue score relative to the issue scoring of other states. For example, if you give a pro-Free Trade answer, it may help you in the South, but it will hurt you in the Midwest. This is all done by issue scores. I would highly recommend reading [Liquid Astro's blog on issue scores](https://blog.newcampaigntrail.com/side_bl/liam/reader/#5).

### answer_score_issue_json variables
* ***"answer"*** is the PK of the answer you're giving effects to.
* ***"issue"*** is the PK of the issue that will be the focus of the answer.
* ***"issue_score"*** is the issue score of the answer in question. The numerical value works just like other stuff related to issue scoring does.
* ***"issue_importance"*** is a numeric value that sets the importance of said issue. It's a raw number rather than solely a decimal like issue_score.
   * Try setting this number high and seeing how the map swings. The best Dan Bryan scenarios, like 1896, use high importance (like 14) on issue scores at the start of the game, then see the numbers decline as the game goes on and the player has already defined their key stances on the issues.

```js
        "model": "campaign_trail.answer_score_issue",
        "pk": 771,
        "fields": {
            "answer": 3310,
            "issue": 30,
            "issue_score": -0.5,
            "issue_importance": 1
        }
```

## campaignTrail_temp.answer_score_state_json

answer_score_state_json is the third and final of three types of answer effects. These apply on a state-by-state basis. Mileage here may vary, and issue scoring may benefit you more depending on the situation. 

### answer_score_state_json variables
* ***"answer"*** is the PK of the answer you're giving effects to.
* ***"state"*** is the PK of the state that will be affected.
* ***"candidate"*** is the PK of the candidate you are playing as. Otherwise, the answer effect will not do anything.
* ***"affected_candidate"*** is the PK of the candidate who will be affected.
* ***"global_multiplier"*** is a numeric value that changes the affected_candidate's polling numbers. Generally, the number should strive to be ~1% of the average value of the state_multipliers. So if candidates A and B have 1 and 1.2 state multipliers, for example, 0.02 should give a ~1% boost in the polls nationally, RNG and other factors notwithstanding.

```js
        "model": "campaign_trail.answer_score_state",
        "pk": 8842,
        "fields": {
            "answer": 3315,
            "state": 215,
            "candidate": 77,
            "affected_candidate": 77,
            "state_multiplier": -0.0075
        }
```

## campaignTrail_temp.answer_feedback_json

answer_feedback_json provides the text for all the answer feedback windows.

### answer_feedback_json variables
* ***"answer"*** is the PK of the answer you're giving feedback to.
* ***"candidate"*** is the PK of the candidate who shall receive the answer feedback window.
* ***"answer_feedback"*** is the text of the answer feedback in question.

```js
        "model": "campaign_trail.answer_feedback",
        "pk": 708,
        "fields": {
            "answer": 3310,
            "candidate": 77,
            "answer_feedback": "This is the best theme to touch on, as this is something that is appreciated by all Americans, regardless of party."
        }
```

# Closing

From here, you should have a good understanding of how the game works and what makes everything click. Just write and code however many questions (25, maybe more if the mod is longer).

On a technical level, that's all you *really* need to make a mod. Of course, if you're here to truly make the mod of your dreams, you _might_ need need to understand these variables and how all of them work. The next page will go into detail about advice for writing and planning your mods, and the page after that shall be a guide for CYOA content.