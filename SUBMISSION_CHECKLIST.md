# Submission Checklist

Work through this on day 7, before you send anything. Copy it into your
`REPORT.md` with the boxes ticked, or paste it into your submission email.

Untick anything you didn't do — an honest untick is fine and tells us something
useful. A tick on something you didn't actually do is not fine.

## Files present

- [ ] `README.md` — what this is, how to run it, and **the link to your video**
- [ ] `REPORT.md` — filled in, all sections
- [ ] `LOG.md` — an entry for each of the seven days
- [ ] `AI_USAGE.md` — filled in (write "I did not use any AI tools" if so)
- [ ] `predictions.csv` — in the exact required format
- [ ] `requirements.txt` — the packages you actually used
- [ ] Your notebooks or scripts
- [ ] The original CSVs, unmodified, plus your cleaned version

## `predictions.csv` validity

- [ ] Header is exactly `learner_id,predicted_completed,predicted_probability`
- [ ] Exactly 400 data rows
- [ ] Every `learner_id` from the holdout file appears exactly once
- [ ] `predicted_completed` contains only `0` and `1`
- [ ] `predicted_probability` is between 0 and 1
- [ ] No blank cells anywhere
- [ ] I ran the verification snippet in hint 9b and it printed `looks valid`

## The work itself

- [ ] I computed the majority-class baseline and compared every model to it
- [ ] I did not train and evaluate on the same rows
- [ ] I checked every input column against "would this value exist at the time
      of prediction?", and excluded the ones that wouldn't
- [ ] `REPORT.md` lists the columns I excluded and why
- [ ] I reported precision, recall, F1 and a confusion matrix, not just accuracy
- [ ] I explained what the two kinds of error mean for the program in practice
- [ ] I chose my decision threshold deliberately and said why

## Reproducibility

- [ ] I set a random seed so my numbers come out the same on a rerun
- [ ] I deleted my venv, reinstalled from `requirements.txt`, ran everything
      top to bottom, and it worked
- [ ] Every number quoted in `REPORT.md` is produced by code in the repo
- [ ] My notebooks are saved **with their output visible**
- [ ] No absolute paths like `C:\Users\me\Desktop\...` — use relative paths

## Effort trail

- [ ] At least 10 commits, spread across at least 4 different days
- [ ] `LOG.md` was written as I went, and says which days were low or zero
- [ ] Every hint I opened is disclosed in `LOG.md`
- [ ] `AI_USAGE.md` is honest and complete
- [ ] I can explain every line of code I'm submitting

## The video

- [ ] 5 minutes or less
- [ ] Shows my code actually running
- [ ] Walks through one thing I found in the data
- [ ] Explains one thing I got stuck on and how I got past it
- [ ] The link is unlisted/shared correctly and **I opened it in a private
      browser window to check it works**

## Honesty

- [ ] Everything in this submission is either my own work or disclosed
- [ ] I have not overstated any result
- [ ] Where I don't understand something, I said so rather than hiding it

---

Then send us the repository link (or the zip) and the video link.

If something is incomplete, send it anyway with a note. Late-and-honest beats
absent, and absent is the only thing we can't evaluate.
