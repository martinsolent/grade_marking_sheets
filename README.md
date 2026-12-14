# COM629 step-mark grader guide

A single-page guide to the Excel graders used for marking the COM629 Dissertation Project at Solent University, plus blank versions of the grader that can be set up for any module.

Solent moved from letter grade marks back to numeric marks from September 2024. Under the step marking rules, each criterion has to be given one of a small set of permitted marks (62, 65 or 68 in the 60s, for example). Averaging those marks almost never lands on a permitted mark, so the grader does the averaging and rounds the result to a step mark within its band, the same way every time. The guide explains that rule, every formula in the spreadsheet, and how to mark with it.

## What's on the page

- An explainer video (about two and a half minutes, narrated, with captions) showing how to fill in the grader for one student and what to do if Excel shows [Group]
- A download of the blank COM629 AE2 grader
- A walkthrough video (just over a minute) on setting up a blank grader for your own module
- A download of [blank graders for 2, 3, 4, 5 and 6 criteria](downloads/blank-step-mark-graders.zip), with steps for setting one up for another module
- **Part 1, the rules:** bands and step marks, the 0 to 10 scale, choosing a template, and the rounding rule, with a slider to try it
- **Part 2, how it works:** each tab and each formula, with a breakdown of what every part of the formula does
- **Part 3, build your own:** building a grader from an empty workbook, and what to change for more or fewer criteria
- **Part 4, grade a student:** step-by-step marking with screenshots of the real sheets and a worked example
- An animated walkthrough and a working copy of the grader that runs in the browser
- A short list of common questions and fixes

## How the grader works

Each workbook has four tabs:

| Tab | What it does |
|---|---|
| Feedback Breakdown | Student, date and tutor details, and a 0 to 10 score for each criterion, which picks the band |
| Rubric | The marking criteria. An X appears under the band each score points to |
| Overall Grade Mark | A step mark is chosen for each criterion. The sheet averages them, rounds to a step mark and adds the descriptor. Written feedback goes here |
| Lists (hidden) | The step marks each score allows, used by the dropdowns and checks |

The step mark dropdowns only offer marks that fit the score, using `INDIRECT` with named ranges (`Score_6` is 62, 65 and 68). The final grade comes from a single `LOOKUP` against the rounding thresholds. Empty fields turn red and a "Still to fill in" line lists anything missing, so a sheet can't produce a grade until it's complete and consistent.

## Before you type: check for [Group]

If Excel's title bar says **[Group]**, more than one sheet tab is selected, and anything you type or delete goes into all of them. Right-click a sheet tab, choose **Ungroup Sheets**, and check that [Group] has gone before carrying on or saving.

In the blank graders, Overall Grade Mark is protected (no password). Each has a single marker, labelled Tutor. Only the step marks and the feedback box are unlocked. Those cells can still be overwritten or cleared while the tabs are grouped, and the Rubric is not protected. To change the layout, use Review › Unprotect Sheet, then protect it again.

## Files

```
index.html                                  the guide
images/                                     screenshots of the grader tabs
videos/filling-in-the-grader.mp4            explainer video
videos/filling-in-the-grader-poster.jpg     still shown before the video plays
videos/setting-up-a-blank-grader.mp4        setting up a blank grader
videos/setting-up-a-blank-grader-poster.jpg still shown before that video plays
downloads/COM629_AE2_Grader_2026.xlsx       blank COM629 AE2 grader
downloads/blank-step-mark-graders.zip       blank graders for 2 to 6 criteria
downloads/blank-step-mark-graders/          the same five workbooks, unzipped
```

The page is plain HTML, CSS and JavaScript in one file, with no build step. Fonts (DM Sans and JetBrains Mono) load from Google Fonts.

## Publishing on GitHub Pages

1. Put these files in the root of the repository, keeping the folder structure.
2. In the repository, go to Settings › Pages.
3. Under Build and deployment, choose Deploy from a branch, pick the main branch and the root folder, and save.

The site appears at `https://<your-username>.github.io/<repository-name>/` after a minute or two.

## Updating it

- **Recorded video:** to show an extra recorded walkthrough, set `WALKTHROUGH_VIDEO` near the bottom of `index.html` to a YouTube or Stream embed address, or to the path of an MP4 in the repo.
- **Grader changes:** replace the file in `downloads/`, keeping the same file name, so the download buttons still work. If you change a blank grader, rebuild the zip too. If the layout changes, update the screenshots in `images/` too.
- **Rules change:** the rounding thresholds appear in the spreadsheet formula, in the guide's tables and in the JavaScript arrays `TH` and `RES` that drive the slider and the in-page grader. Change all three together.

## Notes

Tutor grades from the sheet are provisional until internal and external moderation and the Assessment Board. Check the university's academic handbook for the current generic grade marking criteria. The video narration uses a synthetic British English voice (Kokoro text-to-speech).
