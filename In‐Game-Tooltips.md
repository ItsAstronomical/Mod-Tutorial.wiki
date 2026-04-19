Tooltips can be a great way of adding worldbuilding and crucial context. Quite a few mods use them to varying degrees. 

If you're interested in adding them to your own mod, you'll first want to make a list of Tooltips that will be searched for across Questions, Answers, and Advisor Feedback during the game, like so:

```js
tooltipList = [
  {searchString: "Eisenhower", explanationText: "<img src='https://hips.hearstapps.com/hmg-prod/images/gettyimages-514952656.jpg' style='width:50%;height:50%;'><br>The President!"},
  {searchString: "Ike", explanationText: "<img src='https://hips.hearstapps.com/hmg-prod/images/gettyimages-514952656.jpg' style='width:50%;height:50%;'><br>The President!"}
];
```
Later, it'll show up like this. You can choose to add images or remove them as needed.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/1776f739-4323-42b9-be48-63e8cabeac75" />


From here, you'll also add this long line of code to your Code 1. What this does is set up the styling code to change the appearance of text that requires a tooltip. Right now, I have the tooltips' highlight set as small dotted lines below the text, but you can edit the highlight by finding   ```.inner_window_question h3 .mytooltip``` and ```.mytooltip``` and replacing ```border-bottom: 1px dotted #2d2c3a;``` with ```background-color: lightskyblue;```, for example.

```js
let style = document.createElement('style');
style.type = 'text/css';
style.id = 'dynamic-style';

style.innerHTML = `
// DYNAMIC CSS
 .caption-container {
   opacity: 1;
   transition-delay: 0.5s;
   border-bottom: 1px solid #211e49; !important
 }
 
 .caption {
     position: absolute;
     background-color: #333;
     color: #000000;
     padding: 8px;
     border-radius: 6px;
     opacity: 0;
     transition: opacity 0.3s;
     z-index: 1;
     max-width: 200px; 
     text-align: center; 
     left: 61%; 
     top: 4%; 
     transform: translate(-50px, 0px); 
 }
 
 .caption img {
     max-width: 50%; 
 }

  .inner_window_question h3 .mytooltip{
      background-color: #f2f2f2;
      border-bottom: 1px dotted #2d2c3a;
  }

  .mytooltip {
      position: relative;
      display: inline-block;
      cursor: pointer;
      line-height: 0.9em;
      border-bottom: 1px dotted #2d2c3a;
  }

  .mytooltip .mytooltiptext {
      width: 240px;
      background-color: lightgray;
      color: black;
      text-align: center;
      border-radius: 6px;
      padding: 10px;
      position: absolute;
      z-index: 99;
      bottom: -1000%;
      left: 20%;
      margin-left: 60px;
      opacity: 0;
      transition: opacity 0.3s;
      border: 1px solid black;
      pointer-events: none;
      font-size: 13px !important;
      line-height: 1.5em !important;
      font-weight: normal !important;
      font-style: normal !important;
  }

  .mytooltip .mytooltiptext img {
      max-width: 240px;
      height: auto;
  }

  .mytooltip:hover .mytooltiptext {
      opacity: 1;
      transition-delay: 0.5s;
  }


.mytooltip:hover .bubble {
opacity: 1;
transition-delay: 0.5s;
}
.bubble {
  width: 240px;
  background-color: lightgray;
  color: black;
  text-align: center;
  border-radius: 6px;
  padding: 10px;
  position: absolute;
  z-index: 99;
  bottom: 20%;
  left: 20%;
  margin-left: -90px;
  opacity: 0;
  transition: opacity 0.3s;
  border: 1px solid black;
  pointer-events: none;
  font-size: 13px !important;
  line-height: 1.5em !important;
  font-weight: normal !important;
  font-style: normal !important;
}

.mytooltip:hover .bubble-bottom-left:before,
.mytooltip:hover .bubble-bottom-left:after {
opacity: 1;
}

`;

document.head.appendChild(style);
```

Now that you have all of this added into your Code 1, you'll need to paste this long function towards the bottom of your Code 2:

```js
function getTooltips(str) {
        let matches = [];
    
        tooltipList.forEach((tooltip, index) => {
            // Adjust the regex to match searchString potentially surrounded by “ and followed by optional punctuation
          let regex = new RegExp(`(?<=\\b|\\s|^|“)${tooltip.searchString}(?=[.,;!?]?\\b|\\s|”|$)`, 'g');
    
    
            let match;
            while ((match = regex.exec(str)) !== null) {
                matches.push({
                    start: match.index + (match[0].startsWith('“') ? 1 : 0), // Adjust for potential starting “
                    end: match.index + match[0].length - (match[0].endsWith('”') ? 1 : 0) - (match[2] ? 1 : 0), 
                    tooltipIndex: index
                });
            }
        });
    
        // Sort by starting position; if two start at the same position, longer match comes first
        matches.sort((a, b) => a.start - b.start || b.end - b.start - (a.end - a.start));
    
        // Filter out overlaps
        for (let i = 0; i < matches.length - 1; ) {
            if (matches[i + 1].start < matches[i].end) {
                matches.splice(i + 1, 1); // Remove the next match since it overlaps
            } else {
                i++; // Move to next match
            }
        }
    
        return matches;
}
function applyTooltips(str) {
        const matches = getTooltips(str);
        let result = '';
        let lastIndex = 0;
    
        matches.forEach(match => {
            const tooltip = tooltipList[match.tooltipIndex];
            result += str.slice(lastIndex, match.start);
            result += `<span class='mytooltip'>${tooltip.searchString}<span class='mytooltiptext'>${tooltip.explanationText}</span></span>`;
            lastIndex = match.end;
        });
    
        result += str.slice(lastIndex); // Add the remainder of the original string
        return result;
}
    
function applyTooltipsToObject(obj) {
        for (let key in obj) {
            if (typeof obj[key] === 'string') {

              if (obj[key].includes("mytooltip")) {
                continue;
              }
          
                obj[key] = applyTooltips(obj[key]);
            } else if (typeof obj[key] === 'object') {
                applyTooltipsToObject(obj[key]); // Recursive call
            }
        }
}
    
applyTooltipsToObject(campaignTrail_temp.questions_json);
applyTooltipsToObject(campaignTrail_temp.answers_json);
applyTooltipsToObject(campaignTrail_temp.answer_feedback_json);
```

And that should be everything! If you're using CYOA, you might want to add the last three lines of code at the end of your CYOA function so that it fills in anything that doesn't apply when doing question replacement. 
