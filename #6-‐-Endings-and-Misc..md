For many people, a playthrough of a TCT scenario is just as much about the journey as it is about the destination -- the highest electoral map, winning as an underdog, etc, etc. For this reason, the concept and scope of what an ending _could be_ has expanded massively since custom endings were added a little over four years ago. For the final part of the core tutorial, I want to focus on the logic behind constructing endings.

There are three types of ending codes - the default ones defined in Code 1, singular dynamic endings, and the Pages system. We will discuss all three, and I would recommend reading the entire article. While again, you can edit and access most of this via StrawberryMaster's tool, I do want to document how it works to contextualize everything. 

# Endings

## Default Endings

Within candidate_json in your Code 1, each candidate has a field for winning, losing, and no electoral majority. 
- electoral_victory_message
- electoral_loss_message
- no_electoral_majority_message

Here's an example from my 1908 scenario.

```
<h3>Congratulations! You have won the 1908 election.</h3><p>After three attempts, it appears that ''The Great Commoner'' will finally become President of the United States. This will be a shock to many -- most of all, the Republicans, who mocked your campaign as a quixotic crusade. Many of your supporters are overwhelmed with joy.</p><p>It appears that with these returns, the House will be won by the Democrats, while Republicans will retain the Senate. The defeat of Speaker Joseph Cannon is <i>cause célèbre</i> for progressives and Democrats alike.</p>
```

If campaignTrail_temp.multiple_endings is set to false, the game will fall back to the data here. These endings are limited, but sometimes this is all you need. Also, keep in mind that unless you add a scrollbar, the text will run off if it's too long. 

# Singular Dynamic Endings

Before the introduction of the "Ending Pages" system, a lot of scenarios had endings based on your electoral performance. To set this up, you'll paste this into your Code 2. 

Here's a template for it.

```js
campaignTrail_temp.multiple_endings=true

endingPicker = (out, totv, aa, quickstats) => {

if (quickstats[0] < 270) {
    return "<h3>You Won!</h3><p>Yay.</p>"
  }
else if (quickstats[0] < 270) {
    return "<h3>You Lost!</h3><p>Womp Womp.</p>"
  }

}
```
If you want to check specific aspects of the stats, change the 0 in the brackets after "quickstats", such as...

- quickstats[0] -- Checks the amount of electoral votes the candidate you're playing as got.
   - Example: ```if (quickstats[0] >= 270)``` is true if the player got at least 270 electoral votes
- quickstats[1] -- Checks the percentage of the popular vote that the candidate you're playing as got.
   - Example: ```if (quickstats[1] >= 50)``` is true if the player got 50% of the vote or higher
- quickstats[2] -- Checks the raw vote total of the candidate you're playing as.
   - Example: ```if (quickstats[2] >= 7000000)``` is true if the player got at least 7,000,000 votes

If you need to change the image for a specific ending, you can do so by putting this above the return line.
```js
  //If you want to enable replacing the image based upon your performance, copy from here....
    if (used != true) {
        setInterval(function () {
            used = true;
            imgg = document.getElementsByClassName("person_image")[0];
            if (imgg != null) {
                imgg.src = "Image URL goes here.";
            }
        }, 100);
    }
    // to here!
```
If you want to check for a deadlock, you can do ``aa[0].electoral_votes < 270```. aa[0] is the candidate at the highest ranking on the ending page. This is also very helpful for popular-vote-based, statewide endings, since you can set the electoral vote to equal zero in each state, and the game will default to the popular vote to determine placement. 

You can even check who got a certain place. ```aa[0].candidate == 23``` is true if the first-ranking candidate is ID 23. Perhaps you want a specific ending page to trigger if the player candidate finishes in third place? ```aa[2].candidate == 25``` checks if candidate 25 was the third-ranking candidate. 

## Ending Slides

Building off of what we learned from last time, ending slides are a system by which dynamic endings are created. This is done by setting up multiple if... else statements for each page. Essentially, it'll look something like this:

```js
// Page 1
if (condition) {
}
else if (condition) {
}
else if (condition) {
}
else (condition) {
}

// Page 2
if (condition) {
}
else if (condition) {
}
else if (condition) {
}
else (condition) {
}
```

If you'd like to make this in Jet's Tool, you're more than welcome to, but I've [included a template which can be found here](https://github.com/ItsAstronomical/Mod-Tutorial/blob/main/Ending%20Slides%20Template.js).

In any case, pushing a slide is pretty simple stuff:
```js
  e.pages.push(`<h3>Ending Page!!!!</h3><p>It's varied.</p>`)
  e.executable.push([0, (() => {e.image = e.image = 'url'})])
```

The ending page is HTML, just like much of what we've seen in-game already. Also, the 0 in e.executable.push tells the game to send the image in question to the first slide, so you'll need to change that depending on what page you're setting up.

___

As previously established both earlier and in Chapter 5, you have a lot of free range on what to check. You can add endings based on who is running by checking ```if (campaignTrail_temp.candidate_json[0]["fields"].last_name == "Dole")```, for example. You can make it so some endings can only activate if certain variables are enabled; you can check who got second place, etc etc. I do have some bits of advice for preparing the ending slide, however...

- Less common events should be higher up on the if... else statement. That way, you won't get scenarios where a more common occurrence (like winning with 350 electoral votes) activates a specific ending rather than a more uncommon event (like having a win variable of 12).
- Generally, you should try to give each slide a specific purpose, and the endings within it should follow a shared effect. The common trope is usually that Slide 1 is based on the size of your win, Slide 2 is based on who your opponent was, and if you beat them or not, etc., etc. You don't *have* to follow this pattern, but it does work for a reason, being that the player quickly understands how to experiment and unlock new endings. 
   - As long as the player understands what they're doing to get each slide, you should be good. Unless you don't want them to understand what they're doing? 
- If you're doing achievements for endings (which I'll show very shortly), have them in their own if statements at the top of the code. Yes, you can activate achievements at the end.

Anyway, that should be the gist of how the ending system works in TCT.

# CTS Achievements 

Achievements can be added with relative ease. Simply set up the list in your Code 1...

```js
campaignTrail_temp.achievements = {
// Dubya Achievements
"Still The President!" : { 
    "image" : "https://itsastronomical.com/assets/2004/ach/dubyawin.png",
    "description" : "Win re-election as George Bush",
    "cannotBeCheated" : true
  },
"Four More Wars!" : { 
    "image" : "https://itsastronomical.com/assets/2004/ach/morewars.png",
    "description" : "Win re-election with over 400 Electoral Votes as George Bush",
    "cannotBeCheated" : true
  },
"Hated By The People" : { 
    "image" : "https://itsastronomical.com/assets/2004/ach/hated.png",
    "description" : "Win re-election while losing the popular vote, again, as George Bush",
    "cannotBeCheated" : true
  }
}
```

Then, at the top of your Code 2, add this:

```js
function ctsAchievement(achievement, difficultyChecker = true){
    if ((difficultyChecker && campaignTrail_temp.difficulty_level_multiplier<=1)||!difficultyChecker)
        if(campaignTrail_temp.CTS){
        unlockAchievement(achievement);
    }
}
```

Then, call the function whenever the conditions are met:
```js
if (quickstats[0] >= 269 && (aa[1].popular_votes > aa[0].popular_votes)) {
    ctsAchievement("Hated By The People");
}
```

Achievements can be fired off both mid-game with CYOA and in the endings. 

# Historical Results

Simply add this to your Code 1 and edit as needed. You can add more than four candidates or remove rows you do not need. For a better look, spaces before the names in HistNames are recommended.

```js
HistHexcolour=["#ab3a3a","#6d6dad","#b08293","#d3af41"];
HistName=[" George W. Bush"," John Kerry"," Ralph Nader"," Michael Badnarik/Others"];
HistEV=[286,252,0,0];
HistPV=["62,040,610","59,028,444","465,650","755,926"];
HistPVP=["50.7%","48.2%","0.3%","0.6%"];
```

# CTS Modbox Theme

You can set up a custom colored modbox for Campaign Trail Showcase at https://jetsimon.com/cts-mod-box-tool/. If you want to add an image as the header (_2024_, _Things That Never Were_, and _All The Way_ do this), add ```"header_image_url": "url"``` to the bottom line. I've found that 220px wide and 70px long works for this image.

# Custom Themes

You can add a theme selector to either your Code 1 or Code 2. Simply insert this and edit ```const gameThemes``` as needed. ### 

```js
const gameThemes = {
"New Theme" : function() {
  // Insert Theme Code Here
  },
"AmericanHistoryUSA" : function() {
  // Insert Theme Code Here
  }
}

// Replace old theme picker
const themePicker = document.getElementById("themePicker");
const newThemePicker = document.createElement("select");
newThemePicker.id = "themePicker";
newThemePicker.addEventListener("change", gameThemePicked);
let newInnerHTML = "";
for(theme in gameThemes) {
    newInnerHTML += `<option value="${theme}">${theme}</option>`;
}
newThemePicker.innerHTML = newInnerHTML;
themePicker.replaceWith(newThemePicker);

function gameThemePicked() {
    gameThemes[newThemePicker.value]();
}

gameThemePicked();
```

# Custom Credits

You can add a custom Credits screen to your Code 1 by using this system. This is the one found in _2024: Divided States of America_, _2000n_, and _The End of History: 1996_.

For starters, add this to your ```campaignTrail_temp.credits``` table in the Code 1: ```<button onclick='e.creditsPage()'>Credits</button>```

Then, you'll add this to your Code 2:

```js
var changeGameDisp = (hide) => {
    disp = "";
    if (hide) {
      disp = "none";
    }
    document.getElementsByClassName("inner_window_w_desc")[0].style.display = disp
  };

e.creditsPage = () => {
    credits_html = `
    <h1>This uses HTML!</h1>
    <p>Adjust as needed</p>
    </div>
    `
    changeGameDisp(true);
    var spacer = document.createElement("amongusspacerthisisntarealelement");
    spacer.innerHTML = "&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;";
    document
      .getElementsByClassName("inner_window_w_desc")[0]
      .children[1].appendChild(spacer);
      changeGameDisp(true);
      var menuHeader = document.createElement("div");
      menuHeader.classList.add("inner_window_front");
      menuHeader.innerHTML = `<h1 style='font-family: "Times New Roman";'><font color='#0496f7'>Credits</font></h1>`;
      menuHeader.id = "SOTUheader";
      menuHeader.style = "height: 50px;background-color:#2d2d2d";
      var newMenu = document.createElement("div");
      newMenu.classList.add("inner_window_front");
      newMenu.id = "SOTUmenu";
      newMenu.style = `height:260px;background-color:#2d2d2d;color:white;overflow-y: scroll;`;
  
      newMenu.innerHTML = credits_html;
      let z = document.getElementById("game_window");
      var backButton = document.createElement("button");
      backButton.style =
        "position: relative; bottom: -13px; left: -380px; width: 150px; height: 80px;font-size:40px;padding-top:5px;padding-left:8px";
      backButton.id = "backSOTUBtn";
      backButton.innerHTML = `<b>BACK</b>`;
      backButton.onclick = function () {
        document.getElementById("SOTUheader").remove();
        document.getElementById("SOTUmenu").remove();
        document.getElementById("backSOTUBtn").remove();
        changeGameDisp(false);
      };
      z.appendChild(menuHeader);
      z.appendChild(newMenu);
      z.appendChild(backButton);
  
  }
```

# Conclusion

With this, the core of the tutorial is now done. Of course, there are still at least four, larger, more complicated features to go into. I'm saving these for individual modules, which can be found after this Chapter. These are, of course...
- Mid-game VP Switching
- Tooltips
- Soundtracks
- Variable Trackers

The idea is that more and more modules based on individual features will be added to this Wiki as time goes on, with these base six Chapters serving as an entry point that all are recommended to read.

This tutorial isn't going to solve every single hurdle when it comes to modding. Some stuff still requires a degree of trial and error and experimentation. You'll have to toy around with the numbers, the images, and the code until you have a mod you're satisfied with. Part of the reason I decided to finish this tutorial when I did is that the original Discord server for the game was deleted, which cost us around five years of messages in the #mod-help channel. I hope that this tutorial is able to give you the tools and blueprint to build and create a mod for _The Campaign Trail_. If this tutorial stops even one or two people from quitting due to a lack of understanding -- then I'm glad I wrote it.  

God bless,
- Astro