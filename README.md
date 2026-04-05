# Frontend Mentor - Article preview component solution

This is a solution to the [Article preview component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/article-preview-component-dYBN_pYFT). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

### The challenge

Users should be able to:

- View the optimal layout for the component depending on their device's screen size
- See the social media share links when they click the share icon

### Links

- Solution URL: [Add solution URL here](https://github.com/3706188/JS-article-preview)
- Live Site URL: [Add live site URL here](https://3706188.github.io/JS-article-preview/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Javascript

### What I learned

1. I learned that when you need to change to mobile design style, sometimes you sohuld use Javascript, like using class.classList.toggle, to make it change or improve.
2. you can put both mobile and desktop mode in the same class,just using display:none to determine which one to show
3. overflow:hidden can hide the oversize picture, it is convinent when you want to decorate bar with fulled color
4. remember using position:relative when you want to use position:absolute
5. .class:active is used when you hit the button
6. calc(100% + 16px) means 100% height of button and + 16px above ,so that you can float over it

```css
.share-popup {
  position: absolute;
  bottom: calc(100% + 16px);
}
```

### AI Collaboration

Claude, GitHub Copilot
debugging, generating

## Author

- Frontend Mentor - [@yoyo](https://www.frontendmentor.io/profile/yourusername)
