Team alotta swag
# CultureBridge Lab – Build log

## Team
- **Builder:** Milda, Joris, Paulina
- **Product lead:** Joris
- **Researcher:** Kauan, Inass
- **Tester and video lead:** Milda

## App link
https://…

## GitHub repository
None. The app is one HTML file hosted as a Claude artifact.

## First prompt (copied exactly)
"This is our course material. Since we have to use "Theory: Decisions under uncertainty · overconfidence, escalation, groupthink · hypotheses and cheap experiments · evidence-based decisions", what I need you to do now is tell me what the website would include. I'll check, and then you can start building"

(Sent with the 5 course PDFs attached.)

## Three biggest changes we asked the AI for
1. **Combine three team versions into one app:** our teammate's CultureBridge Lab design and tabs, our culture sliders with the live gap map, and Joris's features (money committed, stop rule, experiment costs, Back/Next).
2. **Fix the weak spots against the brief:** a 5-week timeline to show it's used early, a survey kit to show where the scores come from, and a shorter theory section.
3. **Add Joris's improvements:** a "Course model" label on every tab, the course's Persevere / Pivot / Stop / Test again wording, the game studio example, the Knight note and the "each person rated alone" groupthink check.

## What the AI got wrong, and how we fixed it
- It used its own decision words (Go / Pause / Pivot) instead of the course terms. We changed them to Persevere / Pivot / Stop / Test again.
- One version suggested "Persevere" even when no tests had been run. We changed the logic so it says "Test again" until there's evidence.
- The first version didn't show when to use the tool or where the culture scores come from. We added the timeline and the survey kit.
- The radar chart labels were cut off on phones. We fixed the layout.
- One version had a made-up quote. We replaced it with a real quote: [confirm it's from your team's own interview].

## Course theory behind our solution
| Course model | What it means here | Where in the app |
|---|---|---|
| Decisions under uncertainty (Knight, 1921) | Culture fit is unknown until tested | Culture Clash Radar |
| Overconfidence, groupthink, escalation of commitment | Confidence audit (85% → 32%), "who disagreed?", rated alone, pre-mortem, stop rule | Leadership Bias Check |
| Hypotheses and cheap experiments | "We believe… will clash because…", the cheapest test, pass mark set in advance, Say → Do → Commit | Cheap Experiments Lab |
| Evidence-based decisions | Persevere / Pivot / Stop / Test again for each culture area | Integration Brief |

## AI-use declaration

**Tools**
- **Claude:** planning the features, writing the HTML/CSS/JavaScript, merging the three versions, checking against the brief, the video script
- **Lovable:** our teammate's first version

**What for**
- building and merging the prototype
- finding the industry facts (Mercer, McKinsey, BCG)
- drafting the video script and this build log

**What we checked**
- each feature against the I3 brief and the Topic 08 theory
- the clash score and confidence calculations by hand
- the app on a laptop and a phone
- the sources for the industry facts
- that all example data is labelled as invented
- the Daimler-Chrysler figures
