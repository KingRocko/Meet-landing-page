# Frontend Mentor - Meet landing page solution

This is a solution to the [Meet landing page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/meet-landing-page-rbTDS6OUR). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)


## Overview

I built a mobile-first landing page for Meet using Flexbox and CSS Grid to adapt the layout to different screen sizes. The download and “What is it?” buttons change colour on hover, and clamp() lets font sizes and padding adjust smoothly as the viewport changes. In the footer, a translucent linear-gradient() tints the background image while keeping it visible.

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

![](./screenshot.jpg)

### Links

- Solution URL: https://github.com/KingRocko/Meet-landing-page
- Live Site URL: https://kingrocko.github.io/Meet-landing-page/

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow


### What I learned

I learned to check which weights a variable font actually supports before declaring its font-weight range in @font-face. For example, if a font supports weights from 300 to 900, I declare font-weight: 300 900. This tells the browser which weights it can use from that one font file.

I also used clamp() to make font sizes and padding adjust gradually as the viewport changes. Setting a minimum and a maximum kept those values within a useful range, while the viewport-based value in the middle helped the layout resize smoothly between breakpoints. This reduced the visible jumps that can happen when spacing or font sizes change all at once.

The trickiest part was using clamp() to shift an element by gradually reducing its padding-block-start. As the viewport gets wider, the padding shrinks and moves the content upward. I learned that changing how quickly the padding shrinks can also affect how much padding there is at the starting width. Getting the movement right meant checking the padding at both ends of the viewport range.

For the footer, I learned how to layer a translucent linear-gradient() over a background image to give it a colour tint. CSS draws the first background layer on top, so I listed the gradient before the image URL. The transparency in the gradient lets the image show through.

### Continued development

I’d like to get better at making typography and layout elements adapt smoothly as the viewport changes. In particular, I want to practise using clamp() with font sizes and spacing, so I can control how quickly text scales and how far elements shift as the screen gets wider.

I also want to be more deliberate about how I use CSS custom properties. I’d like to develop a consistent naming scheme, define shared values for typography and spacing, and scope component-specific properties to where they’re used. That should make the stylesheet easier to read and make it clearer which parts of the layout will change when I adjust a value.

## Author

- KingRocko
- https://github.com/KingRocko

