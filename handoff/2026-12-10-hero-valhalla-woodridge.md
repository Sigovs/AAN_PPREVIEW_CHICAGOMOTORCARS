# CMC live site update: new hero film + Woodridge cleanup

10 December 2026, updated the same day with the **sound** request · chicagomotorcars.com · front-end only.

1. **Hero slide 1 gets a new film**, the Aston Martin Valhalla (CMC's own footage), **with sound and a sound on/off button** (client request: "Make sure sound is available on the video").
2. **Woodridge, IL replaces Newport Beach everywhere.** The locations panel is already done on live, but three leftovers still say Newport.

Reference build (approved design, already updated): repo `Sigovs/AAN_PPREVIEW_CHICAGOMOTORCARS`, commit `99d9892`, file `index_3.html`.

---

## 1. Hero slide 1: Aston Martin Valhalla

### Files

Upload these to the media library. They are in this package and in the repo under `assets/video/` and `assets/img/hero/`.

| File | What | Size |
|---|---|---|
| `hero-valhalla.av1.mp4` | desktop, 1920×1080, AV1 + AAC audio | 14.6 MB |
| `hero-valhalla.mp4` | desktop, 1920×1080, H.264 + AAC audio (fallback) | 23.9 MB |
| `hero-valhalla-m.av1.mp4` | **phone**, 1080×1920, AV1 + AAC audio | 8.4 MB |
| `hero-valhalla-m.mp4` | **phone**, 1080×1920, H.264 + AAC audio (fallback) | 15.8 MB |
| `hero-valhalla-poster.jpg` | poster, desktop (frame 0) | 0.4 MB |
| `hero-valhalla-m-poster.jpg` | poster, phone (frame 0 of the phone cut) | 0.3 MB |

All four films are 29.2 s, 24 fps, with the original stereo soundtrack (AAC 160 kbps). **If you downloaded them before the sound update, download them again:** the earlier versions had no audio. They are already compressed and measured against the 4K master (VMAF 96–97.5, visually lossless). **Don't let WordPress or an optimisation plugin re-compress them.**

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
- **Still `muted playsinline`, still no `loop`.** The film must start muted, or no browser will autoplay it; the sound button below unmutes it. The end of the film advances to slide 2, as it does now. Only the duration changes, to 29 s.
- **`preload="metadata"`, not `auto`.** Live currently has `auto`, which downloads the whole film on every visit. If your slider waits for `canplaythrough` before it starts, it still works: the approved build does exactly that.
- **Poster on phones:** `poster` can't switch by viewport. If your template can choose it server-side or in JS, use `hero-valhalla-m-poster.jpg` on portrait. If not, the desktop poster is fine.
- **The server must answer byte-range requests (`206`)** for `.mp4`. Safari won't play video without them. WordPress uploads normally do.

### Sound on/off button

The approved build has it working: `index_3.html` plus `assets/js/main.js` (search `hero__sound`) and `assets/css/main.css` (search `Sound`). Below is the same thing translated to the live widget's class names.

**Behaviour:**
- **The film always starts muted.** The button is how the visitor asks for sound.
- **The button shows only while the film slide is on screen.** It's hidden on the photo slide, under reduced motion, and without JS (`hidden` in the markup).
- **`aria-pressed` is the state,** and the icon reads from it: speaker with waves when on, speaker with ✕ when off.
- **While sound is on, keyboard focus in the hero no longer holds the film,** because the visitor is watching by choice. A hidden tab still pauses it.

**Markup:** one button, in two places, because the meter row is hidden on phones:

1. in `.cmc-hero__meter`, right after `<span class="cmc-hero__slide-title">`;
2. as the last child of `.cmc-hero__actions`, for phones.

```html
<button class="btn-3 cmc-hero__btn cmc-hero__sound" type="button" aria-pressed="false" aria-label="Sound" hidden><svg viewBox="0 0 20 20" aria-hidden="true" focusable="false"><path d="M3.5 7.6h2.9L10.2 4.5v11L6.4 12.4H3.5Z" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/><path class="cmc-hero__sound-on" d="M13.2 7.4a3.6 3.6 0 0 1 0 5.2M15.3 5.3a6.6 6.6 0 0 1 0 9.4" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path class="cmc-hero__sound-off" d="m13.4 8 4 4m0-4-4 4" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg></button>
```

**CSS.** It reuses the outline button `btn-3`; only the geometry is new. The circle comes out exactly as tall as the pill beside it, 54 px:

```css
.cmc-hero__sound.cmc-hero__btn { flex: none; padding: 16px; }
.cmc-hero__sound[hidden] { display: none !important; }
.cmc-hero__sound svg { width: 1.375rem; height: 1.375rem; width: 1lh; height: 1lh; display: block; }
.cmc-hero__sound[aria-pressed="false"] .cmc-hero__sound-on,
.cmc-hero__sound[aria-pressed="true"]  .cmc-hero__sound-off { display: none; }
.cmc-hero__actions .cmc-hero__sound { display: none; }            /* desktop: the meter row has it */
@media (max-width: 900px) {                                        /* same breakpoint that hides .cmc-hero__meter */
  .cmc-hero__actions .cmc-hero__sound:not([hidden]) { display: inline-flex; margin-left: auto; }
}
```

**JS:** in `scripts/elementor-widgets/cmc-hero.js`, inside `init(hero)`:

```js
// after: var videos = [].slice.call(hero.querySelectorAll('.cmc-hero__video'));
var sounds = [].slice.call(hero.querySelectorAll('.cmc-hero__sound'));
var soundOn = false;
function filmOnScreen() { return !calm.matches && slides[at] && slides[at].querySelector('.cmc-hero__video'); }
function showSound() { var on = !!filmOnScreen(); sounds.forEach(function (b) { b.hidden = !on; }); }
function setSound(on) {
    soundOn = on;
    videos.forEach(function (v) { v.muted = !on; });
    sounds.forEach(function (b) { b.setAttribute('aria-pressed', on ? 'true' : 'false'); });
    var v = filmOnScreen();
    if (on && v) {
        if (counter) counter.style.setProperty('--cmc-run-state', 'running');
        timerHold(false);
        v.play().catch(function () {});
    }
}
sounds.forEach(function (b) { b.addEventListener('click', function () { setSound(!soundOn); }); });
```

Then three small edits in the same function:

```js
// 1. go(i): right after nameSlide(i);
showSound();

// 2. standDown(): first line
sounds.forEach(function (b) { b.remove(); }); videos.forEach(function (v) { v.muted = true; });

// 3. hold(): let a listener keep watching; only a hidden tab still stops the film
function hold(on, always) {
    if (on && !always && soundOn) return;
    /* ...existing body unchanged... */
}
document.addEventListener('visibilitychange', function () { hold(document.hidden, true); });
```

`go()` already restarts the film from 0 every time it comes back. With sound on, it comes back with sound; browsers allow that after the click.

### Check after deploy

- Desktop Chrome: DevTools → the video's `currentSrc` should end in `hero-valhalla.av1.mp4`.
- Phone (portrait): `currentSrc` should end in `-m.av1.mp4`, or `-m.mp4` on older iPhones. The car should sit in frame, not a sliver of it.
- **Sound:** the button appears once the film is playing. Click → you hear it and the icon switches. Click again → muted. On the photo slide there is no button. Check on a real iPhone: the phone copy sits at the right end of the button row, level with "Sell Your Car".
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
