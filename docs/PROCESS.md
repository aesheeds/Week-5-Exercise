# My Process

## What I Built

Using my previous project "Salon Aurora," I implemented a search feature in the Services page of the site. Here, when the user types out a keyword such as "color," "cut," or "treatment," services that include the keyword are shown, while others are hidden. 

## How Did Micro-Iteration Feel?

While it seems easier (and at times can be) to just ask GitHub Copilot to implement these types of features, it does help to go step by step and see how these models implement changes. I definitely learned more than I would have if I had just told it to add a search feature to my services page. Each step, I got to see the code it created and got to ask questions regarding implementation and why it chose to code in that way. It also helped me refresh some of my past knowledge of my previous coding classes, specifically client-side scripting and its usage of event listeners and DOM manipulation. I also got to learn how to implement accessibility passes. These are things I would have probably missed if I had just asked it to implement a search feature. 

## What did Self-Review Catch?

Self-review mainly caught edge case considerations rather than full-on errors. Even then, the type of edge cases found was mainly to make the code more robust, which wasn't exactly needed in this simple feature implementation. One issue that it did find was for the final step, the accessibility pass. The issue was this one line of code: `<div id="no-results-message" ... role="status">`. When there are no results, the JavaScript code updates two different lines of code that basically use the dynamic announcement `aria-live="polite"`, which will then make screen readers announce changes twice, once from the live region and another in the status role. That was a big issue, since there's no reason for those who need screen readers to go through that annoyance. Copilot fixed its mistake, and now there is only one announcement call.

## Tool Impressions

I felt that the GitHub Copilot agent on VS Code was very powerful. Even compared to the Claude Code extension on VS Code, Copilot Agent did a great job. I also liked that it still had direct access to my files. Next time, I will try the Claude Web, since I would like to see how the secure cloud sandbox works. What I did dislike was the token usage, which I will talk more about later. 


## Self-Review Patterns

As I mentioned before, Copilot found a lot of "considerations" after being asked to check its code. Most of the time it was to make the code more robust or able to handle some very specific edge cases, such as style check limitations or little logic quirks. Of course, there was that one bug I mentioned previously. Other than that, I was not able to find errors that it missed.

## Browser tool vs. CLI comparison

One main difference between the browser tool and CLI tool was the token usage. Even though I was doing very small steps, some of which only produced 2 lines of code, my token usage was significantly more than Claude Code CLI. The terminal tool felt like it could do a lot more with little token usage. Though, this could also be my own inexperience using Copilot and it choosing its own models as I did each step. I do like that the copilot agent is easier to understand, especially as I am a visual learner and deeply appreciate the little code chunks inside the chat. 

## When to Use Micro-Iteration

The best time to use micro-iteration is for tasks that could be broken down into small chunks and still be relatively easy and quick to complete, such as UI features and form validation. It is also good when you need to go through code step by step to completely understand what is happening. I would skip this workflow when it's to set up multiple empty files. Such as just asking Claude or Copilot to create 4 different .html files. Also, tiny changes do not need to be broken down into more tiny tasks. 