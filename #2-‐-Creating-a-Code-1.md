Once you have everything from the Intro ready, you should be able to begin making your Code 1. For today, we're going to start by making a base Code 1 for a 2004 Bush vs. Kerry mod. As I said before, you'll need to go into [Jet's Code 1 Tool](https://jetsimon.com/jets-code-one-tool/) to begin.

Some bad news to make clear before we begin: You'll notice there's a feature to Import/Export. While these do work, if you're making edits after the fact, this feature can break, so I would recommend creating everything you'll need to edit here in one fell swoop. Which shouldn't be too difficult! After all, a Code 1 is fairly simple to edit.

Jet's Code 1 Tools are fairly simple to understand, but this should clear up most questions. Follow along with this tutorial on through the left sidebar on the Tools site.

<img src="https://github.com/ItsAstronomical/Mod-Tutorial/blob/main/assets/code1tool.png?raw=true" width="800">

Once you begin, you'll notice you can choose an existing Code 1 template. If you know of a scenario set in a similar period to your mod, choose that template before you begin and just edit from there. 

## Breakdown

Before we begin, let's give a solid understanding of what's in a Code 1. There are a handful of different tables of data, which are how the game processes the data. At the core of everything is the following...

* **campaignTrail_temp.global_parameter_json** - Global settings such as question count, maximum RNG swings, and other things.
* **campaignTrail_temp.election_json** - List of the possible elections to play.
* **campaignTrail_temp.temp_election_list** - Lists the elections that appear in the dropdown.
* **campaignTrail_temp.candidate_json** - List of all candidates and running mates.
* **campaignTrail_temp.running_mate_json** - Sets up which members of candidate_json are running mates to other Candidates.
* **campaignTrail_temp.opponents_default_json** - List of candidates that appear in a given election. The list here must match the Code 2, or the mod won't function.
* **campaignTrail_temp.opponents_weighted_json** - Functions the same as opponents_default_json.


## Election Info

We're going to circle back to the theme part towards the end and begin with the "Election" section. In short, you can edit the following here.

* Displayed Election Year (display_year), which sets the name of the mod in the dropdown and what the mod's file name should be
* Election Image, which sets the image of the Election Intro URL
* Advisor Image, which sets the Advisor Feedback URL
* And of course, Election Summary, which lets you put HTML code in the description.

<img src="https://raw.githubusercontent.com/ItsAstronomical/Mod-Tutorial/refs/heads/main/assets/code12004.png" width="800">

For the election description, there's a handful of HTML knowledge that will serve you well. This isn't meant to be an HTML tutorial but since the Code 1 and ending pages use HTML, it'll be useful to know.

First, the `<p>` tags will be your best friend. Image #1 below shows the summary box with the "p" tag, and Image #2 shows us what the summary box looks like without it. Noticed how squished it all is without the p tag?

<img src="https://raw.githubusercontent.com/ItsAstronomical/Mod-Tutorial/refs/heads/main/assets/box1.png" width="800">

<img src="https://raw.githubusercontent.com/ItsAstronomical/Mod-Tutorial/refs/heads/main/assets/box2.png" width="800">

There are a few other useful tags and HTML-related things you may want to know. 
* `<ul>` starts an unordered bullet list, while `<li>` is the content in that list. So something like `<ul><li>Bush will have to do X</li><li>Bush will have to do X</li></ul>`. 
* `<b>` and `<i>` make the text bold and highlighted respectively
* To end a tag, simply repeat it with a / after the first bracket. For example, `<p>This is a full tag, properly enclosed</p>`. Notice how the `</p>` ends the paragraph?

If you wish to add a scrollbar, you'll need to use a custom `<div>` tag, like so
`<div style="overflow-y:scroll;height:190px">Put the rest of the description here</div>`

<img src="https://raw.githubusercontent.com/ItsAstronomical/Mod-Tutorial/refs/heads/main/assets/noscrollbar.png" width="800">
<img src="https://raw.githubusercontent.com/ItsAstronomical/Mod-Tutorial/refs/heads/main/assets/scrollbar.png" width="800">


With all of this in mind, you can make a pretty good intro page! Just look at this one. I used a single `<p` tag, then a `<ul>` and two `<li>`s.

`<p>George Bush's narrow victory in 2000 set him up for a troubled and unpopular tenure. The September 11th attacks on the United States rallied popular support around him, but with the country fully engaged in the War on Terror, confidence in his leadership has begun to slip.</p><ul><li>George Bush must emphasize foreign policy and call upon his evangelical base, all while defending his domestic record.<ul><li>John Kerry must carefully balance foreign policy while hammering in Bush's domestic failures.</li></ul></li></ul>`

<img src="https://raw.githubusercontent.com/ItsAstronomical/Mod-Tutorial/refs/heads/main/assets/fullintro.png" width="800">

## Candidates/Running Mates

Now that we know some basic HTML, the next part should be pretty easy. You can fill in everything fairly easily, but I'll do some documentation.

* First Name and Last Name are self-explanatory, as are Party and State. Last Name is used as part of the file name for Code 2s on NCT/CTS. So, for example, Bush/Cheney Code 2 would be named `2004_BushCheney.html`.
* Candidate Description works the same way the Election Description does, using HTML.
* Candidate Color chooses their default color. NCT and CTS both feature custom coloring based on the margins in each state. I'd recommend googling color palettes and seeing what works. The site has a color picker tool, which makes selecting the color easy.
* The Victory/Loss/Deadlock Ending Descriptions are used if there are no custom endings, which are stored in Code 2. Not every ending needs custom endings, so feel free to use this as a template for your ending pages: `<h3>Congratulations! You have won the election!</h3><p>Null</p>`

<img src="https://raw.githubusercontent.com/ItsAstronomical/Mod-Tutorial/refs/heads/main/assets/bush.png" width="1200">

Now that you've edited the candidate, you might have scrolled down to the bottom and are wondering what a PK is. It's basically like an ID number for the game to call certain objects, such as candidates, states, etc, and while your mod can use any ID, the best option might be to use existing PK matchups, especially assuming you plan to use the Code 2 tool. 

<img src="https://raw.githubusercontent.com/ItsAstronomical/Mod-Tutorial/refs/heads/main/assets/PK.png" width="600">

For your convenience, I'll give a list of possible PKs from the base game.

* For 2020, the candidate PKs are 300 for Joe Biden and 301 for Donald Trump.
* For 2016, it's 200 for Donald Trump and 201 for Hillary Clinton.
* For 2016a, it's 165 for Clinton, 166 for Trump.
* For 2012, it's 16 for Barack Obama, and 17 for Mitt Romney.
* For 2000, it's 77 for George Bush, 78 for Al Gore, and 79 for Ralph Nader. Useful as a template for mods with a third-party candidate whose appeal is spread evenly.
* For 1988, it's 152 for George H.W. Bush, and 153 for Michael Dukakis.
* For 1976, the candidate PKs are 91 for Jimmy Carter and 92 for Gerald Ford.
* For 1968, it's 23 for Richard Nixon, 24 for Hubert Humphrey, and 25 for George Wallace.
* For 1960, it's 105 for John F. Kennedy, and 106 for Richard Nixon.
* For 1948, it's 116 for Harry Truman, and 117 for Thomas Dewey.
* For 1916, it's 142 for Woodrow Wilson, and 143 for Charles Evan Hughes.
* For 1896, it's 20 for William McKinley, and 21 for William Jennings Bryan.
* For 1860, it's 67 for Abraham Lincoln, and 68 for Stephen A. Douglas.
* Finally, for 1844, it's 131 for James Polk, and 132 for Henry Clay.

Minor candidates come after the main two playable ones. So, for example, 202 is Johnson/Others in 2016, and 203 is Jill Stein. Some scenarios, like 1896, 1960, and 1968, only have three candidates, however. So, for my 2004 mod, I'll be using the PKs from 2000, which are as follows: **77, 78, 79, 80**. Bush will be 77, Kerry will be 78, Nader will be 79, and Badnarik will be 80. 

The reason why you'd want to use existing PKs is so you can start with a template on Jet's Code 2 Tool. I'll be using Bush/Cheney and Gore/Lieberman in 2000 as templates for the two sides, respectively.

As shown below, there's less work you'll need to do for running mates - stuff like Candidate Color doesn't matter, and there's no endings needed. Their PK doesn't matter as long as you set them up as a running mate for their specific candidate, like so. 

<img src="https://raw.githubusercontent.com/ItsAstronomical/Mod-Tutorial/refs/heads/main/assets/edwards.png" width="1200">

By now, I've added three running mates for Mr. Kerry. So my current Candidate List will look like

* George Bush, with a PK of 77, is set as playable
  * Dick Cheney, with a PK of 177, is set as one of Bush's running mates
* John Kerry, with a PK of 78, is set as playable
  * John Edwards, with a PK of 278, is set as one of Kerry's running mates
  * Dick Gephardt, with a PK of 279, is set as one of Kerry's running mates
  * Wesley Clark, with a PK of 280, is set as one of Kerry's running mates
* Ralph Nader, with a PK of 79
* Michael Badnarik, with a PK of 80

## Miscellaneous 

As this section's title says, this part of the tutorial focuses on the "Misc" section of the Code 1 tool. There are a few options here, most of which are self-explanatory.
* Credits: You can set it to be some text. There's a custom credits screen, which will be in a later tutorial.
* Question Count: Sets the Question Count on both sides. You can reset this number in Code 2 for certain candidates if needed.
* Ending Text Color: While this is black by default, if you're using a dark mod theme, this can come in handy.
* Title: Usually just "The Campaign Trail", but change as needed
* Custom Quote: Sets some little text below the title. Looks better on NCT.

Wow, we're almost there!

<img src="https://raw.githubusercontent.com/ItsAstronomical/Mod-Tutorial/refs/heads/main/assets/w-minus.png" width="1000">

## Theme

Unfortunately, this is not a Photoshop tutorial. For editing images, I would suggest [Pixlr](https://pixlr.com/) or [paint.NET](https://www.getpaint.net/). 

If you want the New Campaign Trail text, this should work (and it also serves as a template for the recommended banner size, 819px wide and 248px tall).

<img src="https://preview.redd.it/h2vxm3x3hpl81.png?width=819&format=png&auto=webp&v=enabled&s=29bc863c077364f04b9a9e494fa7b7dc1030c461" width="800">

You'll notice the theme colors are already made clear in the tool - Header is red, Window is blue, Container is white, and Inner Window is light blue. A few years back, I'd have to share a visual chart showing which one is which but this makes it much more clearer.

As I said before, the recommended banner size is 819x248, but what about the background image? Well, it depends. I tend to use 1609x1024 as the dimensions, as seen here. However, I use background-size: cover to ensure that the background image doesn't loop on the screens. 

<img src="https://itsastronomical.com/assets/1920/blended.png" width="400">

If you want to ensure that your background image doesn't loop, place the code below inside of your Code 1 after you finish saving it.

```
styling = document.createElement("style");
document.head.appendChild(styling);          
styling.innerHTML = `
body {
    background-size: cover;
}
`
```

## Saving your Code 1

Once you've tweaked your Code 1 to your liking, just click the big "Copy to Clipboard" template, paste it in your text editor, and save the file!

Since you've got it in your text editor, you can now edit as needed. For example, Gephardt wasn't showing up as a VP option because for some reason, he wasn't in campaignTrail_temp.running_mate_json. So, as you can see, I added him.

<img src="https://raw.githubusercontent.com/ItsAstronomical/Mod-Tutorial/refs/heads/main/assets/before.png" width="500"><img src="https://raw.githubusercontent.com/ItsAstronomical/Mod-Tutorial/refs/heads/main/assets/after.png" width="500">

You should now have a working Code 1! While a small step, this is important in outlining how the rest of the mod works. Now, onto Code 2. The next page should be in the sidebar on the right.