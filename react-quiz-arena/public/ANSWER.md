# React Quiz Arena: Answers

Name: Jon Erlo T. Hermosa 
GitHub username: @jnerlherms

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

P1: B, because on the names column within the Network tab, there is only 2 appearances of the "question.json"
P2: B, because of the wrong callout for the "questions.json" which results to "Could not load the questions"
P3: C, because of the spelling mistake, the trace back for the dispatch() could not trigger.
P4: A, because of the file "Questions.jsx" which shows the correct answers when the user clicks one of the 4 options and shows red on the selected option if wrong and the rest of the options will be faded out.
P5: B, because of the focus() which triggers the Uncaught TypeError which cannot read the properties of the chosen null during the onClick() event
P6: B, because <Timer> only shows while status is 'active', so it disregards on the finish screen and React runs the effect's cleanup
P7: B, because it sets the interval to a faster tick resulting to a countdown of 2 seconds in every 1 second.
P8: B, because each useLocalStorage runs its own useState, so the two components have separate states
P9: C, because each of the letter of "Ana" being pressed,it re-renders the Leaderboard, and Strict Mode renders twice in development, so 3 × 2 = 6
P10: B, because if SettingsContext.js uses createContext(null), Header sits outside the provider and useContext returns null

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1:
- Saw: the page was blank and the Console said "Too many re-renders".
- Why: onClick={giveBonus()} calls the function while rendering. It sets state during render, which re-renders, which calls it again and repeats the calling.
- Fix: pass the function to itself.

Bug 2:
- Saw: the name box lost focus after every letter I typed.
- Why: NameField was defined inside PlayerCard. Every render created a brand-new component type, so React unmounted the old input and mounted a new one.
- Fix: moved NameField outside PlayerCard and passed value and onChange as props.

Bug 3:
- Saw: clicking Bonus +5 XP added only 1 XP.
- Why: xp is a snapshot for the current render. All five xp calls used the same value, so they all set the same number.
- Fix: used an updater form, so each call builds on the latest value.

Bug 4:
- Saw: clicking Earn a badge did nothing until something else re-rendered the page, like typing in the name box.
- Why: badges.push changed the existing array, and setBadges received that same array. React compares by reference, saw no change, and skipped the re-render.
- Fix: made a new array with the spread operator.

Bug 5:
- Saw: a lone 0 appeared under the buttons before any badge was earned.
- Why: badges.length is 0, which evaluates to 0. React does not render false or null, but it does render the number 0.
- Fix: made the condition a real boolean