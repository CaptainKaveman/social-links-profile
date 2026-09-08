# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Frontend Mentor - Social links profile solution](#frontend-mentor---social-links-profile-solution)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
    - [The challenge](#the-challenge)
    - [Screenshot](#screenshot)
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

### Screenshot

![1440px](./assets/screenshots/browser-screenshot.png)
![375px](./assets/screenshots/mobile-screenshot.png)

### Links

- Solution URL: [https://github.com/CaptainKaveman/social-links-profile](https://github.com/CaptainKaveman/social-links-profile)
- Live Site URL: [https://captainkaveman.github.io/social-links-profile/](https://captainkaveman.github.io/social-links-profile/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned

The biggest thing I learned was how the `transition` property works: `transition: 1s;` is shorthand for `transition: all 1s;`, meaning it animates every animatable property that changes, not just the one you care about. While developing with `transition: 1s;` on the base class, the links would appear to not render at all on load, then grow into full-sized buttons over a second. I later learned this was because Live Server hot-swaps CSS into an already-rendered page, so the browser was genuinely animating from unstyled defaults (no padding, auto width) into my button styles, width and padding included. Scoping it to `transition: color 1s, background-color 1s;` fixed the layout-shifting entirely, and only left a much subtler color fade visible during Live Server's reloads, which is how I later isolated it as a dev-only artifact rather than a real bug.

```css
.social-btn {
  width: 100%;
  display: inline-block;
  padding: 12px;
  color: var(--white);
  background-color: var(--gray-7);
  text-decoration: none;
  border-radius: 8px;
  font-size: var(--fs-para);
  font-weight: var(--fw-m);
  transition:
    color 1s,
    background-color 1s;
}

.social-btn:hover,
.social-btn:target {
  color: var(--gray-9);
  background-color: var(--green);
}
```

Optional method to manually set the padding for the social link buttons. This is what I originally used, but opted for a simplier approach that set the `padding-top` on li selector then use `li:first-child` to remove the `padding-top` on the first link.

```css
li:nth-child(2),
li:nth-child(3),
li:nth-child(4),
li:nth-child(5) {
  padding-top: 16px;
}
```

### Continued development

This project will be developed to become personalized with my name and social media links. I would like to explore some animation changes for the `:hover` states. I would also like to expore using Grid for a project like this, since I tend to initially go with Flex.

### Useful resources

- [MDN CSS Docs](https://developer.mozilla.org/en-US/docs/Web/CSS) - This was helpful to identify the properties available for CSS selectors.
- [Kevin Powell - CSS Guru](https://www.youtube.com/@KevinPowell/videos) - Kevin Powell has helped teach me responsive web design and CSS techniques through his content.

### AI Collaboration

Claude was used to help figure out why the transition CSS property wasn't giving me the behavior I expected.

## Author

- Website - [Kyle Corwin](https://www.kylecor.win)
- Frontend Mentor - [@CaptainKaveman](https://www.frontendmentor.io/profile/CaptainKaveman)
- X - [@KyleCorwin\_](https://www.x.com/KyleCorwin_)
