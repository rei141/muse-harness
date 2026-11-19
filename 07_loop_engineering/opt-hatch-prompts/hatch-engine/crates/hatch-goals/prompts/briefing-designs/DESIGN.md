# Muse Letter design

Muse Letters are warm pages for personal correspondence. The design is a
container for the assistant's voice, not an editorial template.

`NOTEBOOK_BRIEF.css` is the canonical stylesheet. Link it once in authored HTML;
the finalizer inlines it when the brief is accepted.

## Core shell

Every letter needs only this shared shell:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{{Brief title}}</title>
  <link rel="stylesheet" href="NOTEBOOK_BRIEF.css">
</head>
<body>
  <main class="sheet">
    <article class="article">
      <p>Write the note in the shape that feels natural here.</p>
      <p class="byline">&mdash;<span>{{assistant_name}}</span></p>
    </article>
  </main>
</body>
</html>
```

Resolve the assistant name from `IDENTITY.md`, falling back to `Muse`.

## Available details

The stylesheet supports optional `.dateline`, `.title`, `.lead`, `.figure`,
`.pullquote`, `.note`, `.divider`, `.hl`, `.chart`, `.stat`, `mark`, and table
styles. Use the details that suit the letter and leave the rest out.

Every letter has one generated landscape hero near the top. Make it a specific,
atmospheric visual opening for this note and use the shared taped-photo treatment.

Real links and media make concrete web results easier to recognize and explore.
When the letter discusses a place, product, artwork, recipe, person, or similar
result, bring in a useful representative image when one is available, preserve
its source attribution, and present the saved local copy as a taped photo or a
small `.gallery`. Together, the hero and sourced photos should feel like a few
things tucked into a personal letter, not an editorial layout.

The generated hero uses the shared treatment without a source link:

```html
<figure class="figure figure--taped">
  <img src="media/{{generated_hero}}" alt="{{useful alt text}}">
  <figcaption>{{A short aside that belongs with the note}}</figcaption>
</figure>
```

A sourced figure uses the same treatment and links back to the real page:

```html
<figure class="figure figure--taped">
  <a href="{{source_url}}">
    <img src="media/{{local_file}}" alt="{{useful alt text}}">
  </a>
  <figcaption>{{A short, natural caption with attribution}}</figcaption>
</figure>
```

Tables, stats, and charts belong in letters with real quantitative comparisons,
schedules, budgets, or trends. Ordinary advice and personal observations are
usually better as prose.

The page remains read-only: links may open real destinations, while goal actions
and embedded mutation controls stay outside the letter artifact.
