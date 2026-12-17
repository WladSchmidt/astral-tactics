# Astral Tactics

A 2D browser space battle game I’m building with JavaScript and the HTML5 Canvas API, inspired by classic tactical fleet games like *Thorvarium*.

Live Demo: [astraltactics.com](https://astraltactics.com)

---

## Why I Built This

I started this project as a Computer Science student to apply what I was learning in class to a real, working application. 

Instead of jumping straight into big game engines like Unity or Phaser, I wanted to build everything from scratch with pure JavaScript and `<canvas>`. I wanted to understand how things actually work under the hood: handling game loops, updating coordinates, detecting collisions, and managing user input without third-party abstractions.

---

## How I Built It & Using AI to Learn

Astral Tactics started as a Foundation Year project at Solent University, where I also presented it to my class. I built it with heavy assistance from AI tools — to be transparent, much of the initial code was AI-generated, and my role was directing, testing and fine-tuning it rather than writing every line myself.

Now in Year 1 of Computer Science, I am working through the codebase module by module to understand it properly — the game loop, vector physics, collision detection and input handling — and refactoring parts in my own code as I learn. My goal is to be able to explain and defend every system in the game, and to build my next projects from scratch.

---

## Core Features

- **Custom Game Loop:** Uses `requestAnimationFrame` to handle physics updates and redraws smoothly.
- **Inertia & Movement:** Ships accelerate, turn, and drift in space using basic 2D vector physics.
- **Simultaneous Actions:** Movement, rotation, and shooting run concurrently without blocking each other.
- **Backend & Deploy:** Integrated with Firebase for basic persistence and hosted on Vercel.

---

## Tech Stack

- **Frontend:** JavaScript (ES6+), HTML5 Canvas, CSS3
- **Backend / Database:** Firebase
- **Hosting / Domain:** Vercel / Custom domain via IONOS

---

## What I Learned & What’s Next

**Key takeaways so far:**
- Managing canvas redraw cycles without tanking the frame rate.
- How tricky event handling gets when multiple keys are pressed at the same time.
- The importance of keeping object state separate from rendering logic.

**Next steps:**
- [ ] Refactor entity management to make adding new ship types easier.
- [ ] Improve collision accuracy for different projectile speeds.
- [ ] Add sound effects and better mobile/touch support.
