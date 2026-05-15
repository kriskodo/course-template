# Self-Study Course Template

Starter repo for self-studying a CS / technical course. Designed for the "textbook + recorded lectures + projects" shape (e.g. MIT OCW, Stanford open courses, NPTEL, Northwestern Tarzia courses, etc.).

It pairs with Claude (or any AI coding assistant that reads `CLAUDE.md`) to act as a Socratic tutor that tracks your progress, quizzes you, and refuses to do your projects for you.

## First-time setup (forking for a new course)

1. `cp -r course-template ~/kris/projects/<your-course-name>`
2. `cd ~/kris/projects/<your-course-name> && rm -rf .git && git init`
3. Open `CLAUDE.md` and replace `<COURSE_NAME>` with the actual course (e.g. `MIT 6.006`).
4. Open `README.md` (this file) and add the course's resource URLs in the "Course Materials" section below.
5. Duplicate `progress/01-example/` once per lecture: rename to `01-<topic>`, `02-<topic>`, ... and fill in `read.md`, `watch.md`, `project.md` headers.
6. Populate `SCHEDULE.md` with the milestone list.

That's it. Now ask your AI tutor: **"what should I do now?"**

## Course Materials

Fill these in for your course:

- **Course page:** <url>
- **Lecture videos:** <url>
- **Lecture slides:** <url>
- **Projects / assignments:** <url>
- **Textbook:** <title + author>

## How to Use This Repo

1. Open `SCHEDULE.md`. Work milestones in order. Each milestone bundles **read → watch → project** for one lecture.
2. For each milestone, open `progress/NN-<topic>/` and work the three files in order: `read.md`, then `watch.md`, then `project.md`.
3. Tick the boxes in `SCHEDULE.md` as you finish each step — that is your progress tracker.
4. Pace assumes ~2 milestones per week. Adjust to your schedule.

## Folder Layout

```
<your-course>/
├── README.md            # this file
├── SCHEDULE.md          # milestone list + checkpoints
├── CLAUDE.md            # AI tutor instructions
└── progress/            # one folder per milestone
    └── NN-<topic>/
        ├── read.md      # textbook sections + notes
        ├── watch.md     # lecture + self-check
        └── project.md   # project slice for this milestone
```

## License

MIT — see source repo for details. Use this however you want.
