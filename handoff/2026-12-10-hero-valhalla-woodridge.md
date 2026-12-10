# CMC live site update: new hero film + Woodridge cleanup

10 December 2026 · chicagomotorcars.com · two changes, both front-end only.

1. **Hero slide 1 gets a new film**, the Aston Martin Valhalla (CMC's own footage).
2. **Woodridge, IL replaces Newport Beach everywhere.** The locations panel is already done on live, but three leftovers still say Newport.

Reference build (approved design, already updated): repo `Sigovs/AAN_PPREVIEW_CHICAGOMOTORCARS`, commit `99d9892`, file `index_3.html`.

---

## 1. Hero slide 1: Aston Martin Valhalla

### Files

Upload these to the media library. They are in this package and in the repo under `assets/video/` and `assets/img/hero/`.

| File | What | Size |
|---|---|---|
| `hero-valhalla.av1.mp4` | desktop, 1920×1080, AV1 | 14.0 MB |
| `hero-valhalla.mp4` | desktop, 1920×1080, H.264 (fallback) | 23.2 MB |
| `hero-valhalla-m.av1.mp4` | **phone**, 1080×1920, AV1 | 7.8 MB |
| `hero-valhalla-m.mp4` | **phone**, 1080×1920, H.264 (fallback) | 15.2 MB |
| `hero-valhalla-poster.jpg` | poster, desktop (frame 0) | 0.4 MB |
| `hero-valhalla-m-poster.jpg` | poster, phone (frame 0 of the phone cut) | 0.3 MB |

All four films are 29.2 s, 24 fps and have no audio track. They are already compressed and measured against the 4K master (VMAF 96–97.5, visually lossless). **Don't let WordPress or an optimisation plugin re-compress them.**

The phone files are **not** the desktop film cropped. They are a separate vertical cut, reframed shot by shot so the car stays in frame. That's why the phone needs its own sources.

### Markup

On the homepage, replace the `<video>` in `.cmc-hero__slide[data-slide="0"]`, which currently plays `Visual-Brake-Video-1.mp4`, with the code below. Swap the `src` values for the real media-library URLs; WordPress may add `-1` to file names.

```html
<video class="cmc-hero__video"
       poster="/wp-content/uploads/hero-valhalla-poster.jpg"
       muted playsinline
       preload="metadata"
       aria-hidden="true" tabindex="-1">
  <source media="(max-aspect-ratio: 1/1)" src="/wp-content/uploads/hero-valhalla-m.av1.mp4" type='video/mp4; codecs="av01.0.08M.08"'>
  <source media="(max-aspect-ratio: 1/1)" src="/wp-content/uploads/hero-valhalla-m.mp4"     type="video/mp4">
  <source src="/wp-content/uploads/hero-valhalla.av1.mp4" type='video/mp4; codecs="av01.0.08M.08"'>
  <source src="/wp-content/uploads/hero-valhalla.mp4"     type="video/mp4">
</video>
```

- **Keep the four `<source>` elements in this order.** The browser plays the first one it can, so phones take the vertical cut, AV1 goes first, and H.264 catches Safari on devices without AV1 hardware.
- **`media="(max-aspect-ratio: 1/1)"` means any portrait viewport.** It is the same condition the hero CSS already uses for portrait.
- **Still `muted playsinline`, still no `loop`.** The end of the film advances to slide 2, as it does now. Only the duration changes, to 29 s.
- **`preload="metadata"`, not `auto`.** Live currently has `auto`, which downloads the whole film on every visit. If your slider waits for `canplaythrough` before it starts, it still works: the approved build does exactly that.
- **Poster on phones:** `poster` can't switch by viewport. If your template can choose it server-side or in JS, use `hero-valhalla-m-poster.jpg` on portrait. If not, the desktop poster is fine.
- **The server must answer byte-range requests (`206`)** for `.mp4`. Safari won't play video without them. WordPress uploads normally do.

### Check after deploy

- Desktop Chrome: DevTools → the video's `currentSrc` should end in `hero-valhalla.av1.mp4`.
- Phone (portrait): `currentSrc` should end in `-m.av1.mp4`, or `-m.mp4` on older iPhones. The car should sit in frame, not a sliver of it.
- The film ends and slide 2 comes in. A visitor with reduced motion still gets the still slide.

---

## 2. Woodridge: three leftovers still say Newport Beach

The locations panel is already right on live. These still say Newport:

1. **Menu, all pages:** "Newport Beach, CA · Opening soon" → **"Woodridge, IL"**. The text appears in the header dropdown, the phone menu and the Showrooms list in the menu.
2. **Homepage, the "Some cars only make sense in person" band:**
   "…Tonganoxie in Kansas. Newport Beach, California, opening soon."
   → "…Tonganoxie in Kansas. **Woodridge, Illinois, opening soon.**"
3. **About page, Woodridge card:** its "See on map" link still searches Newport Beach. Point it to
   `https://www.google.com/maps/search/?api=1&query=Woodridge%2C+IL`

Then **search the theme and Elementor for "Newport"**. Nothing visible should still say it. Also check page meta descriptions.

**Optional:** replace `Woodridge-1.mp4` (3.3 MB) with `loc-woodridge.mp4` (1.8 MB, same picture, web-encoded). Use `loc-woodridge-1200.jpg` as its poster.

Facts in this update: Woodridge has **no address, hours or own phone yet**. It uses the main line, 630-221-1800. Don't add any until CMC supplies them.
