# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshots](#screenshots)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

The challenge also suggests three ideas to test yourself:

1. Write semantic HTML and use the correct elements for the content. ✅
2. Get the solution to look similar to the design. ✅
3. Reduce the font size on smaller screens without media queries. ❌ (not done yet, see [Continued development](#continued-development))

### Screenshots

| Viewport | Screenshot |
| --- | --- |
| Desktop, 1280×800 | ![Desktop 1280x800](./screenshots/1280x800.png) |
| Tablet / portrait, 960×1440 | ![960x1440](./screenshots/960x1440.png) |
| Mobile, 393×852 | ![Mobile 393x852](./screenshots/393x852.png) |
| Small mobile, 375×667 | ![Mobile 375x667](./screenshots/375x667.png) |

### Links

- Solution URL: [GitHub repository](https://github.com/Tahinasoa/frontendmentor-blog-preview-card)
- Live Site URL: [tahinasoa.github.io/frontendmentor-blog-preview-card](https://tahinasoa.github.io/frontendmentor-blog-preview-card/)

## My process

### Built with

- Semantic HTML5 markup (`main`, `article`, `time`, `footer`)
- CSS custom properties for the colors
- Flexbox for the page and card layout
- Fluid card width with `min()`, no media queries
- [Figtree](https://fonts.google.com/specimen/Figtree) from Google Fonts (only the 500 and 800 weights)

### What I learned

**1. Spacing: browser defaults, `gap` and `margin`.**
I was lost with the spacing because `<p>` and `<h1>` have default margins that I never wrote, and in a flex container those margins add up with `gap`. I could not tell where each space came from. The fix was to reset the margins, set one `gap` on the card for the normal rhythm, and use `margin-top` only for the exceptions in the design:

```css
h1,
p {
    margin: 0;
}

article {
    display: flex;
    flex-direction: column;
    gap: 0.75rem; /* the normal rhythm between all children */
}

.author {
    margin-top: 0.75rem; /* exception: 12px gap + 12px margin = 24px */
}
```

**2. `alt=""` is a valid and intentional choice.**
I thought every image needed a description. An image that is purely decorative, or that repeats information already in the text (like an avatar next to the author's name), should have an empty `alt` so screen readers skip it.

```html
<img class="author-avatar" src="assets/images/image-avatar.webp" alt="" />
```

**3. `border` and `outline` are not the same thing.**
I wanted to remove a border with `border: none`, but what I was seeing was actually the browser's focus `outline`. An `outline` is drawn outside the element and does not take space in the layout. Browsers use it to show which element has keyboard focus, so removing it carelessly hurts keyboard users.

**4. Smaller semantic details.**
`<main>` instead of `<section>` for the page wrapper, `<time datetime="2023-12-21">` so the date is machine readable, a real `<a href>` inside the title so the title can receive focus and hover, and a `<footer>` inside the `<article>` for the author. I also learned that an `<a>` without an `href` can't be reached with the `Tab` key.

### Continued development

Things I know I still need to work on:

- **`clamp()` for fluid font sizes.** I did not implement it. I understand the idea (`clamp(min, preferred, max)`), but I could not see the effect while resizing, and I did not want to ship code I can't observe. Next step: test it with exaggerated values, check the computed `font-size` in DevTools, then apply it to the real sizes.
- **Focus style.** My hover and focus state only changes the title color to yellow, which has very low contrast on a white background, and I set `outline: none`. I want a visible focus style that doesn't rely on color alone (for example a thick underline).
- **CSS selectors.** The bare `footer` selector also styles the author `<footer>` inside the card. It should become a class like `.attribution`. I also want to move away from `article > img` towards classes only.
- **HTML details.** Use `&amp;` (I wrote `&amp` without the semicolon), set `alt=""` on the decorative illustration, add `width`/`height` on images, and add a `<meta name="description">`.
- **Units.** Use `rem` consistently instead of mixing `px` and `rem`, and remove outdated comments in the CSS.

### Useful resources

- [Frontend Mentor challenge page](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS) - the "Ideas to test yourself" section gave me a clear checklist to review my own work.
- [MDN: `clamp()`](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp) - the reference I will use to finally understand fluid typography.
- [Utopia fluid type calculator](https://utopia.fyi/clamp/calculator) - generates `clamp()` values from a min and max size.
- Chrome DevTools (box model view in the Computed tab) - helped me see where margins and padding come from.

### AI Collaboration

I used **Claude** (Anthropic) throughout this project, and only Claude. I used it as a reviewer and tutor more than as a code generator.

**How I used it**

- **Self-review checklist.** I asked how to check my own work after finishing the challenge. Claude gave me a method: compare with the design, test responsiveness, test keyboard focus, run Lighthouse, validate the HTML. It then fetched the challenge page and pointed me to the "Ideas to test yourself" section.
- **Comparing my build to the design.** I shared screenshots of the design and of my result. Claude listed visible differences: spacing, line-height, card border, tag size, and the attribution text.
- **Code review "like a teacher".** I pasted my HTML and CSS and asked for corrections with explanations. Claude reviewed the semantics (`main` vs `section`, `time`, `footer`, `alt` text, link in the title) and the CSS (selector consistency, a single spacing mechanism, `rem`, tokens, `clamp()`).
- **Spacing fix.** I asked Claude to fix my `margin` and `gap`. It explained browser default margins and the `padding` / `gap` / `margin` split, and gave a corrected stylesheet that I adapted.
- **Debugging keyboard focus.** I could not reach my links with `Tab`. Claude listed the possible causes (`<a>` without `href`, `all: unset` hiding the outline, testing mistakes) and showed me how to use `document.activeElement` to check.
- **Lighthouse.** I shared my scores and metrics, and Claude helped me read them and suggested re-testing in a private window, because a Total Blocking Time of over 5 seconds looked more like a test-environment issue than a code issue.
- **Writing this README.** Claude analysed my code and our conversation, and asked me questions before writing.

**What worked well**

- Asking for explanations ("explain like a teacher") instead of only fixes. The reasons behind each point are what I retained.
- Sending real code and screenshots rather than describing problems. Answers were specific.
- Claude asked me questions and flagged what I had not done yet (like `clamp()`) rather than letting me claim it.

**What didn't work, or needed care**

- **`clamp()` did not click.** Claude explained it several times with examples, including how `vw` works, but I still could not see its effect on my page, so I left it out. Reading about it was not enough, I need to experiment with it myself.
- **Some suggestions were wrong or off.** Claude first called a section of the challenge page something it is not, and one of its early `clamp()` examples used values that reached the maximum too quickly. I had to check things against the real challenge page and in the browser.
- **I applied advice "more or less correctly".** Some corrections were only partially applied in my code (see Continued development). Understanding a suggestion and implementing it fully are different steps.
- **Claude wrote part of the spacing CSS.** I adapted that corrected CSS rather than writing it from nothing, so I want to rebuild it myself on the next challenge to make sure I really own it.

## Author

- GitHub - [@Tahinasoa](https://github.com/Tahinasoa)
- Frontend Mentor - [@Tahinasoa](https://www.frontendmentor.io/profile/Tahinasoa)
