# StoryForge

**An AI story director that breaks a draft into scenes, beats and shots, then works through them with you.**

**▶ [Try the live demo](https://ronan1111341.github.io/Book-Editor-Demo/)** · it runs in your browser, no install.

StoryForge reads a chapter the way a film director would. It splits the story into **frames** (the big scenes), each frame into **beats** (the moments that move the story), and each beat into **shots**, with a mood, a camera angle and a short note on how to play it. Every shot comes with a picture, so a writer can see the chapter before they write the next draft. The same characters and look carry from the first shot to the last.

![StoryForge link preview](docs/social-preview.jpg)

> This demo uses a made-up story, *The Lighthouse*, and sample data. It is a small stand-alone version built for show. The real tool is a separate, private project.

## What the demo shows

- **The Director**, the AI co-worker on the left, talks you through each step as you go.
- **Frames:** three scenes from the chapter. Pick one to open it.
- **Beats:** the moments inside that scene, each with a mood (dread, tension, calm, wonder), a shot type and the line from the story it comes from.
- **Shots:** three pictures per beat with a caption and a director's tip. Click a shot to see it full size and step through the sequence.
- **Tidy, Ask me, Write it:** the actions a writer would use on a real draft.

## The problem

Writers who think in pictures often know how a scene should feel but lose track of it across a long book. A storyboard helps, but drawing one takes days, and pictures made one at a time by an AI tend to change the characters' faces, clothes and setting from shot to shot. I wanted a co-worker that breaks a chapter down the way a director would, and shows every shot in the same look from start to finish, so the writer can check the pacing and the feeling before they rewrite.

## My role

I designed StoryForge: the idea of an AI director that works through a story in frames, beats and shots, the screens, and the way the art stays the same from start to finish. I directed AI models to produce the art for this made-up story.

For this public demo I set the requirements and the design and directed an AI coding assistant (Claude) to write the code. Then I reviewed and tested the result.

## Run it

Plain HTML and CSS with a little JavaScript. No build step and no dependencies. Download the repository and open `index.html`, or:

```bash
git clone https://github.com/Ronan1111341/Book-Editor-Demo.git
cd Book-Editor-Demo
python3 -m http.server 8080
```

Then open <http://localhost:8080>.

```
index.html      The page: the Director panel, the passage, frames, beats and shots
style.css       Dark storm theme
img/            The shot pictures for the made-up story
docs/           Link preview picture
```

## Licence

MIT
