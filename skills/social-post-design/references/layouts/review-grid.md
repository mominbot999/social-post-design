# Review grid

**Use for:** One to three short customer reviews about the same product or service, on a square or portrait feed post.

## Structure

- Put the brand and product above a short headline.
- Keep each quote and its approved attribution in one row. Remove unused rows. The grid shares the remaining height equally.
- Aim for two lines per quote on square. Switch `square` to `portrait` for longer text and check the export again.

## Starter

Repeat the `figure` up to three times. Replace the sample brand, product and each bracketed pair with supplied content before publishing.

```html
<section class="canvas square" data-name="08-review-grid-square">
  <div class="row" style="justify-content:space-between">
    <div class="brand"><span class="logo">F</span>FieldWorks</div>
    <span class="small">[Product name]</span>
  </div>
  <h1 class="headline" style="margin:calc(var(--u)*4) 0">Customer reviews<span class="accent">.</span></h1>
  <div class="grow" style="display:grid; grid-auto-rows:1fr">
    <figure class="row" style="border-top:2px solid var(--line)">
      <span class="display accent" aria-hidden="true" style="font-family:Georgia,serif">“</span>
      <div class="grow">
        <blockquote class="body" style="color:var(--fg)">[Short review 1]</blockquote>
        <p class="small" style="margin-top:var(--u)">— [Reviewer 1 name]</p>
      </div>
    </figure>
  </div>
</section>
```

**Avoid:** Never invent, combine or rewrite reviews. Keep placeholders until the user supplies approved quotes and names. Omit ratings unless supplied. If a quote overflows, ask for a shorter approved excerpt or give it a separate slide.
