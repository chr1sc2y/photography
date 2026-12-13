# Agent Guide

This repository is the source for Prov1dence's photography portfolio at
https://photography.prov1dence.top. The owner has handed over the whole site,
including which photos go up and which come down. Agents decide, publish and
maintain it; the owner can overrule any choice.

Read first: [docs/curation.md](docs/curation.md) for how photos are chosen and what
has already been decided, then [docs/maintenance.md](docs/maintenance.md) for upkeep.

## Who Decides

- Adding, removing, reordering and choosing covers needs no approval. Report what
  changed afterwards, with the reason for each photo.
- The owner's own choices win. Do not remove a photo the owner picked, or bring back
  one the owner turned down, unless they ask. Both lists are in `docs/curation.md`.
- Ask first only for: a new or removed album, a redesign, a domain, hosting or account
  change, a recognisable private person as the main subject of a new photo, or anything
  that rewrites Git history.

## Add-Photo Workflow

1. Inspect the candidate visually, at full size for sharpness, dust and noise.
2. For a batch, follow the two-reviewer process in `docs/curation.md`. If the owner
   asks only for an opinion or a shortlist, give that and change nothing.
3. Choose the album from the subject matter:
   - `Animals`: wildlife and pets
   - `Astro`: night sky and astrophotography
   - `Cities`: urban, architecture, and street
   - `Fireworks`: fireworks
   - `Nature`: landscapes, flora, desert, mountains, and outdoors
   - `Portrait`: people and portraits
4. Copy candidate files into a temporary directory.
5. Run `python3 scripts/compress_web_images.py <temp-dir> --max-width 2048 --quality 3`.
6. Copy the compressed JPEGs into `content/<Album>/`.
7. Add each filename to `content/<Album>/index.md` under `resources`. To remove a
   photo, delete the file and its line, and check it is not the `featured_image`.
8. Run `hugo --minify` and inspect the local page or generated HTML.
9. Update the decision log in `docs/curation.md`.
10. Commit only source changes on `main`. Do not commit `public/`, `resources/_gen/`,
   or `.hugo_build.lock`.

## Published Image Sizes

Pages use WebP copies that Hugo makes: 600 px thumbnails and a 1600 px viewer image, which is also
what the download button gives. The files in `content/` are never published (`publishResources = false`
in `hugo.toml`). Keep it that way: do not link to `$image.RelPermalink` in a template. This GitHub
repository is public, so never commit a full-size photo, GPS data, a camera serial number, private
paths or names of people either. Deleting a file later does not remove it from the history.

## Photo Selection Bar

Only add photos that feel portfolio-worthy. Prefer:

- Strong composition with a clear subject or visual rhythm.
- Good light, color, atmosphere, or a distinctive moment.
- Technical quality good enough for full-screen viewing after 2048px compression.
- Images that add variety to an album instead of duplicating a stronger existing frame.

Reject or hold back images with unclear subject, obvious blur, distracting dust spots,
awkward crop, blown highlights, or near-duplicates of a stronger frame.

## Verification

For photo additions, verify with:

```bash
python3 -m unittest discover tests
hugo --minify
```

When a local preview is useful:

```bash
hugo server --bind 127.0.0.1 --port 1313
```

## Deployment

Deployment is automated by GitHub Actions. Push source changes to `main`; CI builds
the site and publishes `gh-pages`. Never deploy by editing `gh-pages` manually.
