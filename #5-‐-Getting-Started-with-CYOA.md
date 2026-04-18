When I first wrote the Mod Tutorial many years ago, CYOA was in its infancy, and people didn't understand how it could change the game. Now, years later, it might be the most important part of this tutorial. So, what is CYOA, anyway?

```javascript
e = campaignTrail_temp;
campaignTrail_temp.cyoa = true

cyoAdventure = function (a) {
   // This line is a comment - but the answer is that it's just JavaScript. 
   // JavaScript is a programming language, especially in conjunction with other coding languages like HTML (basic web structure) and CSS (styling design)
}

```

Put simply, it's a way of having the game run and check code after each question, to create a more dynamic experience. Use cases for CYOA vary. Sometimes, you simply need to check if something happened earlier in the game -- other times, the nature of the campaign can change so drastically it feels like it's own mod.

The goal with this page is neither to serve as a JavaScript tutorial, or be a singular guide for CYOA. Instead, this will be an entry point for the basic and most useful implementations, which should help you understand more complicated things. 

StrawberryMaster, the developer for _Little Big Man_ and _A Lifetime of This_, has put some incredible work into a new Code 2 editing interface that has easy support for a lot of simple CYOA. While I absolutely reccomend using that tool, reading this part of the guide is still reccomended to help contextualize aspects of the code further. If you wish to use their tool, you can do so at https://strawberrymaster.github.io/tct-mod-tool/.

## Getting CYOA Set-up

As shown right above, all you need to do is enable CYOA and create a CYOA function. All of your code will be put within said brackets, and the code will be checked after each question.

## Variables

Perhaps just as important as answer effects these days are variables. Variables are exactly what they sound like - numbers, strings, and other useful data that you want to be able to easily call upon or change as needed. Let's start by defining one.
```js
var econ = 0;
```
Cool! We've got a variable. But by itself, it doesn't really do much. Let's edit our original CYOA function a bit.

```js
e = campaignTrail_temp;
campaignTrail_temp.cyoa = true

// Variables
var econ = 0;

cyoAdventure = function (a) {
   // This line is still a comment - the next line below defines "ans" as "the most recent answer selected"
   ans = campaignTrail_temp.player_answers[campaignTrail_temp.player_answers.length - 1]

   // So this part of the code says "if the last answer the player gave was 13241, add one to the econ variable". You need two equal signs (==) when you're doing an "if statement"
   if (ans == 13241) { 
     econ += 1
   }

   // And this part subtracts one from the econ variable if the answer is 42643 or 23425
   // You can run multiple checks in the same line by dividing with two vertical bars (||). It helps formatting look a bit better.
   if (ans == 42643 || ans == 23425) { 
     econ -= 1
   }

}
```

You can also set variables to be strings of text, or booleans (true/false statements)

```js
var vp = "ferraro";
var replacedVP = false;
```

You've just seen some basic CYOA logic set up. The bulk of code will be if statements, checking if the player did this, or that, or something else, and then adjusting stuff accordingly. Where people tend to get lost seems to be the proper syntax on this code, along with finding the specific ways of editing such code.

## Question Replacing

Probably the most important thing here is the ability to replace questions. 

```js
// For the purpose of question_number and campaignTrail_temp.question_number, you'll need to have the number you call here be one lower than expected
// Both of these values start at 0, so Question 1 is campaignTrail_temp.question_number == 0
// So this code says "if you just wrapped up Question 4, and the econ variable is less than 0, you get this new question instead for Question 5
if (campaignTrail_temp.question_number == 3 && econ < 0) {
  campaignTrail_temp.questions_json[4] = {
      "model": "campaign_trail.question",
      "pk": 23425,
      "fields": {
        "priority": 1,
        "description": "Despite your investments, the economy has remained quite poor. How will your administration message on the economy going forward?",
        "likelihood": 1
    }
  } 
}
```

More complicated mods, of course, might need "else if" statements. "Else if"s basically work to ensure that mutually exclusive stuff doesn't overlap. For example, let's say I'm making a mod, and for Question 7, I have four possible questions I want slotted into that question spot, with differing levels of priority. For example...
- (If the economy is bad) - Economic Crash: How do you respond?
- (If social unrest is high) - Protests have begun: What will you do?
- (If your popularity is high) - Do you want to tour the country
- (If no other conditions are met) - What is your stance on Healthcare?

Your code would be set up like this:

```js
if (campaignTrail_temp.question_number == 5 && econ < -1) {
// For formatting purposes, I will not be putting the question replacement code here again, see above.
}
else if (campaignTrail_temp.question_number == 5 && social < -1) {
// For formatting purposes, I will not be putting the question replacement code here again, see above.
}
else if (campaignTrail_temp.question_number == 5 && cult >= 6) {
// For formatting purposes, I will not be putting the question replacement code here again, see above.
}
else if (campaignTrail_temp.question_number == 5) {
// For formatting purposes, I will not be putting the question replacement code here again, see above.
}
```

With this, the player will get a variety of versions of Question 7, varying on their current playthrough. A mod like Things That Never Were uses else if statements with differing priorities to a large degree. One such example is Questions 29 and 30, which, depending on your variables, causes a litany of October Surprises 

## Candidate/Opponent Replacing

Key to any incumbency simulator is, of course, the ability to change and edit the opponents on the map. The most common system seems to be basing it upon your overall success. Regardless, the code itself is pretty consistent across mods. 

```js
if (campaignTrail_temp.question_number == 21 && wins < 6 && govern >= 1) {
// Changes the name of the Republican Opponent
// Replace the [0] in the code with the number they appear in the Code 1 as needed.
// So because Bush canonically won 1988, the Republicans in this code are listed as the canon winners and appear first.
// Like with question numbers, counting starts at 0
campaignTrail_temp.candidate_json[0]["fields"].first_name = "Bob";
campaignTrail_temp.candidate_json[0]["fields"].last_name = "Dole";
  campaignTrail_temp.candidate_json[0]["fields"].color_hex = "#c53131";
  campaignTrail_temp.candidate_json[1]["fields"].color_hex = "#676ed3";
  campaignTrail_temp.candidate_json[2]["fields"].color_hex = "#549b42";
  campaignTrail_temp.candidate_json[3]["fields"].color_hex = "#b18543";

// All other needed code is placed here too, including new questions based upon who your opponent is 
}
```

Like mentioned before, you can also use Else If statements if you wish to ensure certain opponents take priority over others

```js
if (campaignTrail_temp.question_number == 21 && amendmentOverturn == true) {
 // ...Ronald Reagan???
}
else if (campaignTrail_temp.question_number == 21 && war == true) {
 // Dick Cheney
}
else if (campaignTrail_temp.question_number == 21 && wins < 6) {
 // Bob Dole
}
else if (campaignTrail_temp.question_number == 21 && wins < 4) {
 // George H.W Bush
}
else if (campaignTrail_temp.question_number == 21 && wins < 2) {
 // Dan Quayle
}
```

By now, I hope you do have a pretty good understanding of how a lot of this stuff works. By setting up conditions and checks, you can edit many aspects of the game dynamically. The rest of this chapter/page is going to be sample code for editing other aspects. Really, most of it involves repasting previous code to edit stuff. It's less complicated and scary than it looks.

Feel free to let me know if I didn't clarify something.

## Changing Running Mate

Of course, you might want to pull up the VP selection screen, which is what mods such as __1936: Forward with Roosevelt!__, __The End of History: 1996__, and __Little Big Man__ do. I'll be putting more complicated features within a set of individual guides after the core of the tutorial is done.

```js
if (campaignTrail_temp.question_number == 12 && vp == "gore") {
campaignTrail_temp.running_mate_image_url = "../images/gore-1992.png";
campaignTrail_temp.running_mate_last_name = "Gore";
}
```

## Changing Theme

```js
if (campaignTrail_temp.question_number == 17 && rooseveltDead == true) {
corrr = '<h2>WE'RE ALL GONNA DIE</h2>';
nct_stuff.themes[nct_stuff.selectedTheme].coloring_title = "#000000";
nct_stuff.themes[nct_stuff.selectedTheme].coloring_window = "#000000";
 $("#game_window")[0].style.borderColor = "#000000"
 $(".container")[0].style.borderColor = "#000000"
  document.getElementsByClassName("game_header")[0].style.backgroundColor = nct_stuff.themes[nct_stuff.selectedTheme].coloring_title;
  $("#game_window")[0].style.backgroundColor = nct_stuff.themes[nct_stuff.selectedTheme].coloring_window;
  $(".container")[0].style.backgroundColor = "#FFFFFF";
   document.getElementById("header").src = "https://itsastronomical.com/assets/1992Duke/os_header.png";
   document.body.background = "https://itsastronomical.com/assets/1992Duke/dots.png";
}
```
## Removing Answers
```js
if (campaignTrail_temp.question_number == 12 && wins < 4) { // Removes answer to campaign on achievements if you don't have enough
  for (let i = 0; i < campaignTrail_temp.answers_json.length; i++) {
  const currentAns = campaignTrail_temp.answers_json[i];
    if (currentAns["pk"] === 16285) {
    currentAns["fields"]["question"] = 1;
    }
  }
}

if (campaignTrail_temp.question_number == 19 && droppedGore == false) { // Remove options for other VPs if you kept Al Gore
   for (let i = 0; i < campaignTrail_temp.answers_json.length; i++) {
   const currentAns = campaignTrail_temp.answers_json[i];
     if ([16275, 16277].includes(currentAns["pk"])) currentAns["fields"]["question"] = 1;
   } 
}
```


## Closing

With this, you technically have the technology to make something like the original __Peace With Honor__. However, you might be looking to create something that requires more specific features, which is fair. With that in mind, the next and final section of the "core tutorial" is going to focus on ending slides and other smaller additions. From there, further guides for the specific implementation of features such as the VP switcher, variable tracker, and more will be in a set of individual guides that you can access.

In general, though, some of the more specific features are best added simply by looking through existing code and reading it. The best way to do this is to go to the GitHub ([here is the repo for CTS](https://github.com/campaign-trail-showcase/campaign-trail-showcase.github.io/tree/main/static/mods)), and download the specific file you're looking for. It's proper etiquette to ask if you're using major parts of another project, and you should credit accordingly. I do give modmakers permission to use parts of previously released projects of mine for their own mods. I try to make my code as readable as possible, and so if you decide to go down this route, I hope it's a smooth experience.

See you in the next chapter!
