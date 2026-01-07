# Stock Market Wealth Effect Classification Tool
## Coder Manual

**Project:** Human Validation of LLM Classifications  
**Last Updated:** December 2024

---

## Table of Contents

1. [What You'll Be Doing](#what-youll-be-doing)
2. [Getting Started](#getting-started)
3. [Using the Tool](#using-the-tool)
4. [Classification Guidelines](#classification-guidelines)
5. [Saving Your Work](#saving-your-work)
6. [Resuming a Previous Session](#resuming-a-previous-session)
7. [Troubleshooting](#troubleshooting)
8. [FAQ](#faq)

---

## What You'll Be Doing

You will be reading quotes from Federal Reserve officials (from FOMC meeting transcripts) and classifying whether each quote expresses a belief about the **stock market wealth effect**—the economic mechanism whereby changes in equity prices affect household wealth, consumption, and broader economic activity.

**Why this matters:** We used an AI model (Claude) to classify ~76,000 of these quotes. Your job is to independently classify a sample of 200 quotes so we can measure how well the AI performed. You won't see the AI's classifications—this is a "blind" validation.

**Time estimate:** 200 arguments × ~1-2 minutes each = approximately 4-6 hours total. You don't need to do this all at once—you can save your progress and return later.

---

## Getting Started

### Step 1: Open the Tool

Click this link or copy it into your web browser:

**https://llmhumancodewealtheffect-yfbojxugdgbapfozdf9afi.streamlit.app/**

The page may take 10-30 seconds to load the first time (the server "wakes up" if no one has used it recently). You'll see a loading spinner—just wait.

**Note:** The tool works best on a computer or laptop. If you're on mobile, tap the `>` arrow in the top-left corner to open the sidebar.

### Step 2: Enter Your Name

In the left sidebar, you'll see a text box labeled **"Your Name"**. 

- Type your full name (e.g., "John Smith")
- This identifies your coding in the output file
- **Important:** Your name will be locked after you save your first classification, so make sure it's correct

### Step 3: Confirm the Data Source

Below your name, you'll see **"Data Source"** with two options:

- **"Use default sample"** ← Select this one
- "Upload custom file"

The default sample contains the 200 arguments you need to code. You should see a green message: **"Loaded 200 arguments"**

### Step 4: You're Ready to Code

The main area will show the first argument. You're all set!

---

## Using the Tool

### What You'll See

For each argument, you'll see:

| Section | What It Contains |
|---------|------------------|
| **Argument ID** | A code like "WE_0042" (for tracking) |
| **Economic Variable** | The topic area: Growth, Employment, Credit Markets, or Stock Market |
| **Quotation** | The actual quote from the Fed official (gray box) |
| **Description** | A brief summary of what the quote is about (blue box) |
| **Explanation** | Additional context about the quote (orange box) |

On the right side, you'll see the **Classification** options.

### Making a Classification

Read the quotation carefully (the gray box is most important). Then select ONE of these four options:

1. **STRONG** - Stock markets SIGNIFICANTLY affect the economy
2. **WEAK** - Stock markets have LITTLE/NO effect on the economy  
3. **MODERATE** - Qualified/partial relationship
4. **NONE** - No wealth effect belief expressed *(this is the default)*

Click the radio button next to your choice.

### Adding Notes (Optional)

Below the classification options, there's a **"Notes"** text box. Use this for:

- Quotes that were difficult to classify
- Anything unusual you noticed
- Your reasoning if you're unsure

Notes are optional but helpful for ambiguous cases.

### Saving and Moving Forward

After selecting your classification:

1. Click the blue **"💾 Save & Continue"** button
2. You'll see a green "Saved!" confirmation
3. The tool automatically moves to the next argument

### Navigation Buttons

| Button | What It Does |
|--------|--------------|
| **◀ Previous** | Go back to the previous argument |
| **💾 Save & Continue** | Save your classification and move forward |
| **Skip ▶** | Move to next argument WITHOUT saving (use sparingly) |
| **Jump to: [number] → Go** | Jump to a specific argument number |

---

## Classification Guidelines

### STRONG

Select **STRONG** when the speaker indicates that stock market movements **SIGNIFICANTLY affect** consumption, wealth, or economic activity.

**Look for:**
- Causal language: "drives", "leads to", "weighs on", "translates into"
- Concern about transmission: "will feed through to consumption", "threatens growth"
- Direct linkage between market moves and spending/activity

**Example quotes:**
- "The market decline will weigh significantly on consumer spending through wealth effects"
- "Falling equity prices reduce household wealth and will lead to lower consumption"
- "Stock market corrections pose meaningful downside risks to economic activity"
- "We're concerned that financial market stress will translate into reduced spending"

---

### WEAK

Select **WEAK** when the speaker indicates that stock markets have **LITTLE or NO meaningful effect** on the real economy.

**Look for:**
- Disconnection: "despite market losses", "hasn't translated into"
- Skepticism: "wealth effects are small", "limited impact", "overblown"
- Other factors dominate: "income effects matter more", "fundamentals drive activity"

**Example quotes:**
- "Despite the market correction, consumer spending remains solid"
- "Stock market movements have limited direct impact on most households' spending"
- "The wealth effect is small compared to income and employment effects"
- "We don't see market volatility translating into consumption weakness"

---

### MODERATE

Select **MODERATE** when the speaker indicates a **QUALIFIED or PARTIAL** relationship.

**Look for:**
- Hedging: "some", "modest", "limited but present"
- Conditionality: "if sustained", "depends on magnitude", "could"
- Threshold effects: "only large declines matter", "when prolonged"
- Distribution: "affects wealthy households more", "concentrated effects"

**Example quotes:**
- "Market declines may generate some consumption headwinds, but effects are modest"
- "Wealth effects exist but are smaller than income effects"
- "Significant and sustained market declines could affect spending, but we haven't seen that yet"
- "Higher-income households may reduce spending, but aggregate impact is limited"

---

### NONE (Default)

Select **NONE** when the speaker does **NOT express a wealth effect belief**.

**This includes:**
- Mentions stock markets OR consumption, but not both
- Mentions both but doesn't connect them causally
- Pure market commentary without economic implications
- Financial stability concerns without a consumption/wealth channel
- Forecasts without explaining the mechanism

**Example quotes:**
- "The stock market has been volatile recently" (just market commentary)
- "Consumer spending grew 2% last quarter" (only about consumption)
- "Financial conditions have tightened" (no wealth effect mechanism)
- "We're monitoring market developments" (no causal claim)

---

### Key Principle

**When in doubt, select NONE.** 

The speaker must clearly express a belief about how stock market movements affect consumption, wealth, or economic activity. Simply mentioning both concepts is not enough—there must be a causal connection stated or implied.

### Distinguishing Financial Stability from Wealth Effects

Be careful to distinguish:
- **Financial stability concerns** (credit channels, bank lending, systemic risk) → Usually NONE unless linked to consumption
- **Wealth effects** (household portfolios affecting spending behavior) → Classify as appropriate

If the speaker discusses market stress affecting banks or credit availability (without mentioning household wealth/consumption), classify as NONE.

---

## Saving Your Work

### During Your Session

Your work is saved in your browser as you go. But this is **temporary**—if you close your browser or clear your cache, it's gone.

### Downloading Your Results

**Do this frequently!** I recommend downloading after every 20-30 arguments.

1. Look in the left sidebar under **"Save Results"**
2. Click **"📥 Download Results CSV"**
3. A file will download with a name like: `coded_john_smith_wealth_effect_20241215_143022.csv`
4. Save this file somewhere safe (Desktop, Documents, etc.)

**This CSV file is your work product.** Keep the most recent version—it contains ALL your classifications up to that point.

### When You're Done

When you finish all 200 arguments, you'll see a celebration message. Download the final CSV and submit it according to the instructions you were given.

---

## Resuming a Previous Session

If you need to stop and come back later:

### Before Closing

1. Download your results CSV (see above)
2. Note which argument number you're on (shown in sidebar: "Current: Argument 47")
3. Close the browser—you're done for now

### When You Return

1. Go to the tool URL
2. Enter your name (same as before)
3. Select "Use default sample"
4. In the sidebar, find **"Resume Session"**
5. Click **"Browse files"** and select your downloaded CSV
6. Click **"Load Session"**
7. You'll see a green message: "Loaded X coded arguments"
8. The tool automatically jumps to the next uncoded argument

### Verifying the Resume Worked

After loading:
- Check the progress bar (should show your previous progress)
- Navigate back to an argument you already coded
- Verify your previous classification appears (not the default "NONE")

---

## Troubleshooting

### "The page won't load"

- Wait 30 seconds—the server may be starting up
- Refresh the page
- Try a different browser (Chrome works best)
- Check your internet connection

### "I accidentally skipped an argument"

- Use the **"Jump to"** box to go back
- Enter the argument number and click "Go"
- Code it, then return to where you were

### "My session disappeared"

- This happens if you close the browser without downloading
- If you have a downloaded CSV, use "Resume Session" to reload
- If not, you'll need to start over (sorry!)

### "The tool is running slowly"

- This is normal for cloud-hosted apps
- Each page load takes 1-2 seconds
- If very slow, try refreshing or coming back later

### "I can't see the sidebar on mobile"

- Tap the `>` arrow in the top-left corner of the screen
- The sidebar will slide out
- Note: A computer/laptop is strongly recommended for this task

### "I made a mistake on a previous argument"

- Use "Previous" button or "Jump to" to go back
- Change your classification
- Click "Save & Continue"—it will update your previous answer

### "My name is locked but it's wrong"

- Start a new session with the correct name
- You'll need to re-code arguments, but the name is just for identification

---

## FAQ

**Q: How long should I spend on each argument?**

A: About 1-2 minutes. Read carefully but don't overthink it. If you're stuck after 2 minutes, make your best guess, add a note, and move on.

**Q: What if I'm not sure between two categories?**

A: Pick the one that fits better and add a note explaining your uncertainty. Your notes are valuable for understanding ambiguous cases.

**Q: Can I change my mind about a previous classification?**

A: Yes! Navigate back to it, select the new classification, and click "Save & Continue."

**Q: Do I need to finish in one sitting?**

A: No. Download your CSV, and you can resume anytime.

**Q: What browser should I use?**

A: Chrome or Firefox work best. Safari usually works. Edge is fine too.

**Q: Can I do this on my phone?**

A: Technically yes, but the interface is designed for desktop/laptop. A larger screen makes reading quotes much easier.

**Q: What if the quote mentions "wealth effect" explicitly?**

A: Great—that makes classification easier!
- "Wealth effects are substantial/significant" → STRONG
- "Wealth effects are small/limited/negligible" → WEAK
- "Wealth effects exist but are modest" → MODERATE

**Q: What's the difference between "Description" and "Explanation"?**

A: Description summarizes what the quote says. Explanation provides broader context about why it matters. Both help you understand the quote, but your classification should be based primarily on the quotation itself.

**Q: How is this different from financial stability concerns?**

A: Wealth effects are specifically about household portfolios affecting consumer spending. Financial stability concerns (bank stress, credit channels) should be classified as NONE unless the speaker explicitly connects them to household wealth and consumption.

---

## Submitting Your Final Results

When you've finished coding all 200 arguments:

1. Download your final results CSV
2. Submit the CSV file according to the instructions you were given
3. Keep a copy of your final CSV for your records

---

## Important: Coder Independence

**Please do not discuss specific classifications with other coders** (if there are others working on this project). 

The goal is to measure whether independent human coders agree with each other and with the AI. If coders compare notes, it defeats the purpose of the validation. 

It's fine to ask the project lead about:
- How the tool works
- General questions about what the categories mean
- Technical problems

But please don't ask other coders "What did you put for WE_0042?"

---

## Example Walkthrough

Here's what a typical coding session looks like:

1. **Open the link** — https://llmhumancodewealtheffect-yfbojxugdgbapfozdf9afi.streamlit.app/
2. **Wait for load** — May take 10-30 seconds
3. **Enter your name** — "John Smith"
4. **Confirm data source** — "Use default sample" should show "Loaded 200 arguments"
5. **See Argument WE_0000** — Read the quotation carefully
6. **Decide** — This speaker says "market declines will weigh on consumer spending" — sounds like STRONG
7. **Select STRONG** — Click the radio button
8. **Save** — Click "Save & Continue"
9. **Continue** — Repeat for the next argument
10. **After 25 arguments** — Click "Download Results CSV" in sidebar, save the file
11. **Need a break?** — Download CSV (if you haven't recently), close browser
12. **Next day** — Open link, enter name, go to "Resume Session", upload your CSV, click "Load Session"
13. **Continue** — You'll pick up right where you left off
14. **Finish all 200** — Download final CSV, submit as instructed

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│                    CLASSIFICATION SUMMARY                    │
├─────────────────────────────────────────────────────────────┤
│  STRONG   │ Stock markets → Economy is SIGNIFICANT          │
│           │ "drives spending", "weighs on consumption"      │
├───────────┼─────────────────────────────────────────────────┤
│  WEAK     │ Stock markets → Economy is MINIMAL              │
│           │ "despite market losses", "limited impact"       │
├───────────┼─────────────────────────────────────────────────┤
│  MODERATE │ Stock markets → Economy is PARTIAL/QUALIFIED    │
│           │ "some effect", "modest", "if sustained"         │
├───────────┼─────────────────────────────────────────────────┤
│  NONE     │ No wealth effect belief expressed               │
│           │ (This is the DEFAULT - use when unsure)         │
└───────────┴─────────────────────────────────────────────────┘

SAVE OFTEN: Download CSV every 20-30 arguments!
```

---

*Thank you for your careful work on this project!*
