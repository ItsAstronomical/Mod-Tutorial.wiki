This Mod Tutorial isn't meant to be a writing tutorial, even though writing is probably what takes the most amount of time to do. This is, of course, in part because I don't consider myself a particularly amazing writer. While I do write the bulk of my own projects, I don't think it's anything particularly amazing, and I'm certainly in no position to try to give long-winded tutorials on how to write. Although some parts of their blogs are outdated, I would suggest giving a read to [Liquid Astro on Modding](https://blog.newcampaigntrail.com/side_bl/liam/) and [Writing Right](https://blog.newcampaigntrail.com/side_bl/wr/) as good reads before you begin writing. 

Assuming you understand the flow of an average TCT mod (Code 1 and Code 2), you're now probably preparing to begin writing. This section's aims are not necessarily to tell you *how* to write, but rather to understand how to structure your mod and some general tips. All of these tips apply to both historical mods and more narrative/entertainment-based ones. 

## Outlining

I think it's always a good idea to have an outline for your mod ahead of writing it. Most questions, if not every one, should serve the goal of either furthering the mod's thematic narrative or providing educational worldbuilding. You can sprinkle smaller, less relevant questions that can still worldbuild (such as the 2012 logging question or the **1936: Forward with Roosevelt!** Olympics question) with features such as Bunnyhop. When not overdone, questions like these can still help educate the player about the country or world at large during the time of the election. Stuff like the radio campaign question in **1924: The Silent Decade** also plays into this. 

For example, here's the outline of Bush's side in 2004. I've starred questions that have potential CYOA, which will be placed after all of the normal questions within Code 2.

```
1. Iraq War begins, strategy for victory 
2. Zones of Occupation 
3. Afghanistan War 
4. Lack of WMDs 
5. Saddam Capture? 
6. Democratic Primaries: How to boost Dean? ★
7. Domestic Policy/Struggles 
8. Attack John Kerry ★
9. VP Question 1 ★
10. RNC Speech 
11. Campaign Theme 
12. Swiftboat Veterans ★
13. No Child Left Behind Act 
14. Killian Documents 
15. War on Terror ★
16. Appeal to Hispanics 
17. Debate Kerry ★
18. Civil Unions/Gay Marriage 
19. VP Question 2 ★
20. Second/Third Debate ★
21. Firearm Regulation 
22. 9/11 Commission 
23. Fallujah Invasion ★
24. Bin Laden Clip 
25. Final Campaign Visit 
```
<img src="https://github.com/ItsAstronomical/Mod-Tutorial/blob/main/assets/deancyoa.png?raw=true">

So what's the general outline of this mod? How does each question fit into the general story I'm trying to tell? 

Well, we can begin at the start, where you'll notice the first five questions are solely dedicated to handling the Global War on Terror. It goes without saying, but the handling of the war was probably the most important aspect of Bush's re-election. Despite domestic troubles, the American people felt Bush had enough successes in Iraq and Afghanistan to earn another four years. So, naturally, giving the player more agency over these strategies can result in different events occurring. What if he handled things better? What if he failed to capture Saddam? All of these, to some extent, play into the general election campaign. Question 23, which is about the proposed invasion of Fallujah (which at the time was a major hub for the insurgency), also plays into this story - the campaign was likely delayed until after the election since it caused heavy American casualties, so starting it early may evaporate Bush's advantage on foreign policy.

There are other stories here, too - gun rights and gay marriage emphasize how Bush's strategy involved bringing out his conservative base in droves. Question 7, one on domestic policy struggles, and questions about No Child Left Behind emphasize that Bush's domestic policy was still lacking. The decision to include two separate debate questions is meant to show just how important they were to pulling Kerry from behind into a near tie. Other important and standard campaign events - the RNC, Swiftboating, and the 9/11 Commission - are also brought up to teach the player about the events going on throughout the year.

So, in short, the themes of 2004 are as follows

* 9/11 was important in getting Bush re-elected. Many Americans felt that he played the security angle strongly
* Bush's domestic agenda was not popular, and he was bound to lose an election fought on it (you can see parts of this in 𝚆. too)
* Kerry had a rather rocky spring and summer as the Democratic nominee, but was able to find his footing at the debates.

I'm not saying this is a perfect way of designing mods, or the definitive telling of the story of Bush/Cheney 2004. Hopefully, this breakdown helps you understand that a good outline can really help bring a mod to life.

## Writing Suggestions

While writing, there are a lot of missteps I would suggest looking out for. Let's begin with this image, with two obvious ones.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/a42bc718-db37-45f6-ba87-b5ef86f73769"/>


* The first issue is that there's a pretty obvious imbalance of text between answers. There's a giant trope in a lot of older mods, where the best answer often tends to be the longest one with the most context and nuance. You can probably see this in some of my older works (2022 Pennsylvania Governor), and it can be jarring and prevent the player from weighing all their options evenly (which is what we want if the goal is for them to learn something).
* The second is that the text cuts off and pushes other answers down below the box set for the answer text. While it's up to you, I would advise avoiding run-offs, especially if your goal is to bring the player into a world or time period they might not fully grasp.

Some other suggestions I would make.

* Giving your candidate/character a voice is pretty important to the mod, especially when you consider that most of the content is made up of answers by the candidate you are playing as. 
   * Donald Trump, featured in scenarios such as 2016 and 2020, and mods like 2024 and American Carnage, is a pretty good example of how this works because most of us understand and can recognize his voice. Reading speeches and books written by the people in question is a good way to emulate their speaking style
   * For this reason, I would seriously avoid writing in second-person for the actual questions. I’ve found that, unless in specific scenarios, it usually only disconnects the player from the story and narrative you’re attempting to tell. It usually can work for endings, though.
* Not every question needs four possible answers. Sometimes three works, and sometimes two is *better* at contrasting the options
   * The first example off the top of my head is from my 2024 mod, where Biden confronts Harris (who the player is playing as) with demands to be more loyal to him, saying “no daylight, kid”. The game presents the player with two options: more forcefully break from him during the campaign, or continue to stick by him as she did historically. A third or fourth option wouldn’t really work here, because it’s a binary decision. 
   * On the flip-side, while one-answer narrative questions can be important, it’s best not to overdo them. They’re not intrinsically necessary for a narrative mod, although a great use of negative space can make some important decisions pop out more, such as with “Bomb the Bastards” In Peace with Honor and the Iraq War vote in W.

## Other Suggestions When Planning

* It's important to have some kind of theme or narrative to your mod, as previously outlined, *especially* so if you're making a rather large mod. I think people often misinterpret this debate as assuming mods need to be "preachy", but I don't think you need to overtly lay out your political views to give a mod a good narrative. Take the example I just brought up with 2004. I would argue it has enough of a narrative to work for what it is (which is a smaller project anyway).
* Less is more - it might sound fun to make a 50-question mod, but it's a little tough to make it land. Don't be afraid to trim stuff down if it causes the mod to lose focus. Replayability is one of the best parts of the game!
* The modding scene has always grown by experimentation. If you think your mod is better without any of these suggestions, then it's your call! 