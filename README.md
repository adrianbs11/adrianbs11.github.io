# Adrian Barquero-Sanchez

Source for my academic website: https://adrianbs11.github.io

I am a Professor of Mathematics at the Universidad de Costa Rica, working in
number theory and arithmetic statistics.

## Notes for editing

The site is a single static page, `index.html`, with no build step.

- **New paper**: copy one `<li class="pub">` block to the top of the
  Publications list, set `data-kind` to `journal` or `preprint`, and update
  the count under the heading.
- **New event**: copy one `<li>` block to the top of the Activities list.
- **New student or ancestor**: in the Genealogy section, copy a `leaf` block
  (student) or a `node` plus `stem` pair (ancestor).
- **Photo**: replace `assets/photo.jpg` (600 × 800 px).
- **Colors and fonts**: all defined in the `:root` block at the top of the file.
