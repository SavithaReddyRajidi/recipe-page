# Frontend Mentor - Recipe page solution

This is my solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm).  
I built this project using HTML and CSS to practice page structure, spacing, styling lists and tables, and making a layout responsive for smaller screens.

## Overview

### The challenge

Users should be able to:

- View the recipe page on desktop and mobile screens
- See a clear and readable layout for the recipe sections, including preparation time, ingredients, instructions, and nutrition

### Screenshot

![Recipe page screenshot](./screenshot.png)

### Links

- Solution URL: [Frontend Mentor solution](https://www.frontendmentor.io/solutions/REPLACE-WITH-YOUR-FRONTEND-MENTOR-SOLUTION-LINK)
- Live Site URL: [GitHub Pages live site](https://savithareddyrajidi.github.io/recipe-page/)
- Repository URL: [GitHub repository](https://github.com/SavithaReddyRajidi/recipe-page)

## My process

### Built with

- Semantic HTML5 markup
- CSS
- Flexbox
- Responsive design using media queries

### What I learned

This project helped me practice structuring a webpage into clear sections using HTML and styling them carefully with CSS. I worked on spacing, padding, border radius, list styling, dividers, and creating the nutrition table so that the layout matched the design more closely.

A major part of this project was learning how to make a desktop layout adapt to smaller screens without breaking the overall design. I had to adjust widths, image sizing, padding, and section spacing to make the page responsive while still keeping the desktop version intact.

One thing I’m most proud of in this project is that I was able to apply my HTML and CSS knowledge to build a complete webpage and bring the design to life to a good extent.

One thing I’d like to do differently next time is rely less on AI and external sources, and spend more time figuring things out independently so I can strengthen my problem-solving skills.

Here is one responsive CSS pattern I used to adapt the layout for smaller screens:

```css
@media (max-width: 600px) {
  .recipe {
    width: 100%;
    margin: 0;
    border-radius: 0;
    padding: 0;
  }

  #hero {
    width: 100%;
    display: block;
    border-radius: 0;
  }
}
```

### Challenges I faced

Some challenges I encountered involved layout and spacing issues, especially when trying to match the design accurately. I found it tricky to style elements like the preparation box, list spacing, dividers, and the nutrition table while keeping the page visually balanced.

Making the page responsive for smaller screens was another challenge, since I had to adjust widths, padding, and section spacing without breaking the desktop layout. I worked through these issues by testing the page section by section, refining the HTML/CSS structure, and adjusting the styling until the layout looked closer to the intended design.

### Continued development

In future projects, I want to improve:

- Writing cleaner and more consistent CSS class names
- Building responsive layouts faster and with less trial and error
- Matching spacing and typography to a design more accurately
- Becoming more confident with mobile-first responsive design

### AI Collaboration

I used ChatGPT during this project mainly for:

- debugging layout and spacing issues
- understanding how to structure the page more clearly
- fixing problems with image sizing, padding, dividers, and table styling
- learning how to make the page responsive step by step

I still wrote and edited the code myself, but AI helped me understand what was going wrong and how to approach the fixes more systematically.

## Author

- Frontend Mentor - [@SavithaReddyRajidi](https://www.frontendmentor.io/profile/SavithaReddyRajidi)
- GitHub - [@SavithaReddyRajidi](https://github.com/SavithaReddyRajidi)