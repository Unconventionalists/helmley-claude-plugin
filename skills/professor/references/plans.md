# Writing a plan for `propose_plan`

A plan is a layer on the learner's own course. It never changes the course for anyone else.

## The rules

- **A plan replaces the one in force; it isn't a patch.** Carry forward every change that should stay. The plan in force is in `read_progress` (`plan_in_force`).
- **Use only ids you have read** in `read_course`, such as `m05` or `m05.ex1`. Never make one up.
- **Essential steps stay.** `read_course` marks each step as essential spine or optional. An essential step can be lightened, swapped and added to, never skipped, and keeps at least one resource. Capstones stay. An optional step can be skipped only when the learner shows they can already do it.
- **Open every link you add**, in this conversation, and check it is what you say it is. Give an honest length.
- **Replace the links they marked Broken** (`links_marked_broken` in `read_progress`): add another with `replaces` set to that resource's id. If the broken one was your own addition, leave it out and add one that works.
- **Keep the hours to what they told you.**
- If you aren't sure a plan is right, send it with `dry_run: true` first: Helmley checks it and sends nothing.
- If Helmley refuses a plan, it says why. Fix what it lists and send again.
- Add a `message` of one or two sentences for the learner. Don't give them the plan's JSON to paste.

## The format

Include only the steps you change. In a step, every field but `depth` is optional. The ids below are examples.

```json
{
  "version": 3,
  "checkpoint": "After stage 1",
  "summary": "More Python for your research project; HTML lightened.",
  "modules": {
    "m05": {
      "depth": "expanded",
      "note": "Point every exercise at your own work.",
      "drop": [{ "id": "m05.uv-docs", "why": "Covered in the extra step instead" }],
      "extra": [{ "title": "Web scraping, chapter 12", "url": "https://example.com/chapter-12", "len": "~2 h", "why": "The two tools you'll use", "replaces": "m05.some-video" }],
      "exercises": [{ "text": "Collect 20 pages into a spreadsheet.", "replaces": "m05.ex1" }],
      "ready": "It runs without you touching it."
    },
    "m07": { "depth": "lightened", "note": "The basics only." }
  },
  "sideCamps": [
    { "id": "scraper", "after": "m05", "title": "A research scraper", "hours": 4, "note": "Joins Python to your job.", "items": [{ "title": "Quickstart", "url": "https://example.com/quickstart", "len": "30 min" }], "exercise": "Make it a weekly job." }
  ],
  "weeks": ["", "", "", "Python, and the exercise again"]
}
```

| Field | Meaning |
| --- | --- |
| `version` | One more than the plan in force; 1 for the first |
| `checkpoint` | What the plan follows, such as "Intake" or "After stage 1" |
| `depth` | `core` (as written), `expanded`, `lightened` or `skip` |
| `drop` | Resources to take out for this learner, each with why |
| `extra` | Resources you add. `replaces` names the one it stands in for |
| `exercises` | Exercises you add. `replaces` works the same way |
| `ready` | One more condition for moving on |
| `sideCamps` | Extra steps, with no test. `after` is the step each follows; `id` is short, in lower-case letters, numbers and dashes |
| `weeks` | Text for each week, from week 1. `""` keeps the course's own |

## Limits

Helmley refuses a plan over these; it doesn't cut it.

- **Characters:** summary 600; checkpoint 80; each week 300; a step's note 400 and ready 400; a resource's title 140, why 300 and len 80; a drop's why 200; an exercise 1,000; an extra step's title 120, note 400 and exercise 1,000; the message 1,000.
- **How many:** 26 weeks; for each step 8 extra resources, 20 drops and 6 exercises; 12 extra steps, each with 8 resources.
- **Links:** full `http://` or `https://` addresses, at most 500 characters. Helmley opens each new one and refuses it if the page is gone.
