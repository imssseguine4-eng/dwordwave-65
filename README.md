# IvoryPress Blog - A Static Supermarket Deals Blog

This project is a fully-static, responsive blog website built with pure HTML and CSS. It's designed to be hosted on any free static hosting provider like Netlify, Vercel, or GitHub Pages.

## Project Choices

*   **Blog Name**: IvoryPress Blog
*   **Language**: Japanese
*   **Font**: Merriweather (Serif)
*   **Tone of Voice**: Storytelling / Narrative

## Features

*   **Pure HTML & CSS**: No JavaScript or external libraries for fast loading and simplicity.
*   **Elegant Light Mode UI**: A classic and warm light theme with an ivory background, dark brown text, and olive green accents for a literary, premium feel.
*   **Responsive Design**: Mobile-first layout using CSS Flexbox and Grid, ensuring a great experience on all devices.
*   **SEO Optimized**: Semantic HTML, unique meta tags for each page, and keyword-rich content.
*   **Cross-Browser Compatible**: Styled to work consistently across modern browsers.
*   **Easy to Deploy**: Simply upload the folder to any static web host.

## File Structure

The project follows a clean and straightforward file structure:

```
/
|-- index.html              # Homepage
|-- offers.html             # Main offers page listing all supermarket categories
|-- about.html              # About Us page
|-- contact.html            # Contact page
|-- styles.css              # Single stylesheet for the entire site
|-- articles/
|   |-- checkers-smart-saving-guide.html
|   |-- shoprite-weekly-deals-unlocked.html
|   |-- pick-n-pay-specials-hacks.html
|   |-- woolworths-quality-finds-for-less.html
|   |-- spar-community-savings.html
|   |-- food-lovers-market-fresh-bargains.html
|   |-- boxer-super-deals-deep-dive.html
|   |-- makro-bulk-specials-explained.html
|   |-- bluff-meat-supply-best-cuts.html
|-- README.md               # This file
```

## How to Customize

1.  **Content**: Edit the content directly within the `.html` files. The structure is semantic and easy to follow.
2.  **Styling**: Modify colors, fonts, and layout by editing the `styles.css` file. Variables are defined at the top for easy theme changes.
3.  **New Articles**: To add a new article, create a new HTML file in the `/articles` directory. Copy the structure from an existing article page to maintain consistency. Then, link to it from `index.html` and `offers.html`.