# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![](./Screenshot0.jpeg)

### Links

- Solution URL: [Solution URL](https://github.com/mh2000hm/four-card-feature-section-master)
- Live Site URL: [Live Site URL](https://mh2000hm.github.io/four-card-feature-section-master/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- CSS Grid
- Mobile-first workflow

### What I learned

I learned to dynamically adjust the font size to improve readability on smaller screens
```css
/* tablet/desktop text presets */
@media screen and (min-width: 48rem) {
  .text-preset-1 {
    font-size: 2.25rem;
  }

  .text-preset-2 {
    font-size: 2.25rem;
  }
}
```

I learned how to use CSS Grid to create two dimensional layouts
```css
body {
  display: grid;
  grid-template-rows: 1fr auto;
  min-height: 100vh;
}
```

I learned how to absolutely position a child relative to its parent
```css
.card {
  position: relative;
  overflow: hidden;
}

.ribbon {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 8px;
}
```

### Continued development

I would like to learn how feature like subgrids can be used to create more complex two dimensional layouts

### Useful resources

- [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Grid_layout/Basic_concepts) - This article is a good reference for learning the basics of CSS Grid
- [Grid Garden](https://cssgridgarden.com/) - This is a great game for practicing CSS Grid
