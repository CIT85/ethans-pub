# Project: Better Futures

**Description:** A reader's guide to utopian and dystopian speculative fiction. Focused on how novels like Le Guin's *Always Coming Home* and Kim Stanley Robinson's *The Ministry for the Future* imagine, test, and sometimes repair possible futures.

**Key Facts/Inspiration:**
1. Le Guin's *Always Coming Home* is an anthropological utopia, showing a future society through ethnography, story, and poem rather than plot.
2. Kim Stanley Robinson's *The Ministry for the Future* is a "how-to" climate-repair novel structured around a fictional international institution.
3. The tradition runs from More's *Utopia* (1516) through Le Guin's *The Dispossessed* to Ted Chiang's work—speculative fiction as a laboratory for social alternatives.

## Page 1: Home
```text
(Paste AI Content Here)
Imagining Tomorrow: The Power of Speculative Futures

In an era defined by rapid technological change, ecological crisis, and global uncertainty, speculative fiction is no longer just escape—it is an essential tool for survival. Dystopian narratives warn us of the dark paths our current trajectory might forge, while utopian visions remind us that alternative ways of living, organizing, and thriving remain within our reach. By projecting today’s anxieties and aspirations into tomorrow, these stories create a critical space where we can question the status quo and rehearse the future before it arrives.

"The fiction of better futures" challenges the notion that the current world order is inevitable. Through radical imagination, utopian and dystopian literature allows us to examine the ethical, social, and environmental consequences of human action. Whether mapping out post-capitalist societies or navigating severe climate realities, these texts offer both practical blueprints and profound philosophical inquiry, urging us to actively shape the world we wish to inhabit.
Where to Start

- Thomas More, Utopia (1516): The foundational text that named the genre and sparked centuries of debate on the ideal society.
- Ursula K. Le Guin, The Dispossessed: A masterclass in "ambiguous utopia" comparing an anarcho-communist moon with a capitalist planet.
- Ursula K. Le Guin, Always Coming Home: A rich, anthropological exploration of a far-future California living in sustainable harmony.
- Kim Stanley Robinson, The Ministry for the Future: A gritty, plausible "how-to" novel detailing the economic, political, and technical steps needed for climate repair.
- Ted Chiang, Exhalation: A brilliant collection of philosophical speculative short stories questioning free will, technology, and human ethics.
```
## Page 2: About
```text
(Paste AI Content Here)
Blueprint for Better Futures: Our Mission & Vision

Speculative fiction has evolved from early philosophical idealisms into a sophisticated dialogue on human resilience and systemic transformation. At the heart of our project is the belief that imagining better futures requires both deep cultural reimagining and realistic actionable frameworks. The literary continuum—stretching from Thomas More’s Utopia (1516) through Ursula K. Le Guin’s The Dispossessed to the contemporary philosophical inquiries of Ted Chiang—demonstrates how authors across centuries have used fiction to critique their present and map out human possibilities.

Our research specifically highlights two pivotal modes of modern speculative writing: the anthropological utopia and the procedural repair novel. In Always Coming Home, Ursula K. Le Guin offers a groundbreaking anthropological depiction of the Kesh people in far-future California, showing how society can flourish through ecological balance, non-hierarchical community, and rich cultural rituals. Complementing this visionary tradition, Kim Stanley Robinson’s The Ministry for the Future serves as a pragmatic "how-to" climate-repair novel, wrestling directly with geoengineering, central banking, and international law to show how humanity might actually survive and repair a warming planet.
Three Ideas That Define the Genre

- The Long Continuum of Speculative Critique: From Thomas More’s founding vision in 1516 to Le Guin's radical political worlds and Ted Chiang’s precise ethics, speculative fiction serves as a persistent, evolving tradition of social commentary.

- Anthropological Utopia as Living Practice: As demonstrated in Le Guin's Always Coming Home, utopia is not merely a static political system, but a living, cultural way of being centered on community, ritual, and ecological integration.

- Procedural "How-To" Fiction for Real-World Repair: Modern classics like Robinson's The Ministry for the Future move beyond pure idealism, offering realistic, policy-driven, and technical roadmaps for solving systemic global crises like climate change.
```
## AI Session Link
[Link to AI Chat](https://share.gemini.google/u4Pn3XTxwq5p)

## Week 4: Design & Layout
- Primary: #2D6A4F
- Accent: #E9C46A
- Text/Background: #1B1B1B

I chose this combination because I thought it was a nice earthy/sci-fi palette. I especially like the green color

Font Stack: 'Trebuchet MS', 'Lucida Sans Unicode', 'Lucida Grande', 'Lucida Sans', Arial, sans-serif

## Week 5: Accessibility & Layout
We switched font sizes from pixels to REMs to make our text more accessible. The font sizes will be scaled relative to the device used, not to an absolute standard. So someone needing enlarged text will be able to more easily read text with REMs.

We added both margin and padding to the cta-box. Padding effected the inner space between the border and the content, while margin changed the space outside of the border, creating more area from other elements on the screen.

## Week 7 Engineering Notes

### Specificity Audit

**Selector audited:** `.cta-box h2`
**Specificity score:** 0, 1, 1
**Breakdown:** 0 IDs, 1 class (`.cta-box`), 1 element (`h2`)

**Why this score is necessary:**
The global `h2` rule (specificity 0, 0, 1) sets base heading styles for the
whole page. Inside the `.cta-box`, the heading sits on top of a textured
purple background and needs white text with a dark `text-shadow` to stay
readable. The descendant selector `.cta-box h2` scores 0, 1, 1 — higher than
the global `h2` (0, 0, 1) — so it wins the cascade without needing
`!important`.

The class on the parent container is enough to win because:
1. It outranks the bare element selector on its own.
2. It stays low enough that a future more-specific rule (e.g., an ID on a
   one-off CTA) could still override it if needed.
3. Using a descendant selector instead of a new class on every `<h2>`
   keeps the HTML lighter and avoids repeating class names throughout the
   markup.

This is the same principle used for the hero section (`.hero-section h2`),
which also scores 0, 1, 1 and similarly overrides the global `h2` rule to
make the tagline white against the darkened mural background.

## Week 8 Engineering Notes

### The "Why" Behind the Breakpoint
I chose **700px** for the feature grid to split into two columns. During the
Squish Test, the single-column layout looked comfortable down to about
**720px**, and below that the text block started feeling cramped beside
the image. Setting the breakpoint at **700px** means the two-column layout
only appears when there is genuinely enough room for both halves, and the
stacked mobile layout is preserved everywhere narrower.

### Alignment Logic
The header initially looked misaligned because `<ul>` ships with default
`margin-block: 1em` and `padding-inline-start: 40px` from the browser
stylesheet. That invisible offset pushed the link row down and to the right
relative to the logo, so `align-items: center` was centering against a box
that wasn't where it appeared to be. Zeroing `margin: 0; padding: 0;` on the
`<ul>` removed the phantom space, after which `align-items: center` on the
flex container aligned the logo and links exactly on the same horizontal
line.

### Nesting Benefits
Nesting the `@media` query inside `.feature-grid` (and the heading rules)
keeps each breakpoint next to the selector it modifies. If the grid layout
changes later, the reader sees the base rule and its responsive variant
together instead of hunting for a disconnected media block at the bottom of
the file. It also makes it obvious which selectors have responsive variants
and which don't — a top-to-bottom read tells the whole story. A media query
at the bottom of the file works, but it separates cause from effect and
invites drift between the two.