# Hand-off prompts for other AI builders

When the user wants to build in Lovable, Bolt, v0, Cursor or Windsurf instead of here, give them one prompt they can paste that carries everything: the motion moment, the brand, and the complete source.

## How to write it

1. Finish steps 1 to 4 of `SKILL.md` here first: brief settled, template chosen, copy, palette and type already replaced. The prompt carries a finished starting point, not a description of one.
2. Write the prompt in this order:
   - **One line of intent:** "Build this page exactly as given, then add the sections below."
   - **The motion moment** in one sentence, and the rule that it must stay the loudest thing on the page.
   - **Brand:** name, one-line offer, audience, palette as hex values with roles (ground, ink, accent), fonts with weights.
   - **The complete source** in one fenced block: the full HTML file, with the user's copy and colours already in it. Never summarise or shorten the shader or animation code; builders rewrite what they do not see.
   - **Sections to add** (what it is, how it works, offer or pricing, call to action, footer), each with its real copy.
   - **Rules:** keep the canvas and shader code as given; reduced-motion still frame; no sideways scroll at 390px; render loop paused off screen; no invented testimonials, ratings or awards; images only from the user.
   - **Stack note** for the target: in Next.js or React builders, mount the scene in a client component with a ref and clean up the renderer on unmount; keep three.js at the version in the source.
3. If the prompt is longer than the builder accepts, split it: first message with the source and "build exactly this", second message with the sections.

## Builder notes

- **Lovable, Bolt, v0:** React and Tailwind by default. Ask for the scene as one component file and the sections as separate components.
- **Cursor, Windsurf:** paste the prompt in the agent chat inside the user's own repository, so it follows that project's stack.

The library templates may be used in the user's own and clients' sites. A hand-off prompt is for the user's project; do not post it publicly as a template.
