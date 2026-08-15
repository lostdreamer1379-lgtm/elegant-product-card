Product Preview Card

A custom product preview card built with HTML and CSS as a hands-on frontend practice project.

The project is based on the Frontend Mentor Product Preview Card Component, but the styling was customized to experiment with layout, typography, colors, shadows, custom fonts, and hover interactions.



✨ Overview

This project recreates a perfume product card for Gabrielle Essence Eau De Parfum.

The card contains:

Product category

Product name

Product description

Current and original price

Add to Cart button

Product image

Custom typography

Hover interaction on the card

The main goal was not just to reproduce the design, but to practice building a complete UI component from scratch using HTML and CSS without JavaScript.

🛠️ Built With

HTML5

CSS3

CSS Flexbox

CSS @font-face

CSS transitions

CSS hover states

Custom .ttf fonts

Responsive viewport configuration

🎨 Design & Styling

The original Frontend Mentor challenge uses a perfume product card layout. This implementation adds a more personalized visual direction.

Main Styling Choices

Centered card layout using Flexbox

Two-column desktop card structure

Rounded corners

Custom background colors

Product image shadow

Custom typography

Flexbox-based price layout

Flexbox-based Add to Cart button

Hover shadow interaction

Custom Fonts

Two local fonts are loaded using @font-face:

@font-face {
    font-family: 'MyFont';
    src: url('./Black Mango Regular/Black Mango Regular.ttf') format('truetype');
}

@font-face {
    font-family: 'MyFont2';
    src: url('./pierson-font/pierson-regular.ttf') format('truetype');
}

These are used to give the product title and category a more distinctive visual style.

📁 Project Structure

product-card/
│
├── index.html
├── style.css
├── README.md
│
├── images/
│   ├── favicon-32x32.png
│   ├── icon-cart.svg
│   ├── image-product-desktop.jpg
│   └── image-product-mobile.jpg
│
├── Black Mango Regular/
│   └── Black Mango Regular.ttf
│
├── pierson-font/
│   ├── pierson-light.ttf
│   ├── pierson-regular.ttf
│   └── pierson-thin.ttf
│
└── design/
    ├── desktop-design.jpg
    ├── desktop-preview.jpg
    ├── mobile-design.jpg
    └── active-states.jpg

🧱 HTML Structure

The page is structured around a main product card:

<div class="card">

    <div class="image">
        <img src="./images/image-product-desktop.jpg"
             alt="perfume bottle"
             class="desktop">
    </div>

    <div class="description">

        <h4>Perfume</h4>

        <h1>Gabrielle Essence Eau De Parfum</h1>

        <p>
            A floral, solar and voluptuous interpretation...
        </p>

        <div class="price">
            <strong>$149.99</strong>

            <div class="discount">
                <del>$169.99</del>
            </div>
        </div>

        <div class="add-to-cart">
            <button>
                <img src="images/icon-cart.svg"
                     alt=""
                     class="cart-icon">
                Add to Cart
            </button>
        </div>

    </div>

</div>

This keeps the image, product information, pricing, and action button separated into understandable sections.

🎯 CSS Concepts Practiced

Flexbox

The main card uses Flexbox to create the two-column layout:

.card {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
}

The product information is also arranged vertically:

.description {
    display: flex;
    flex-direction: column;
    gap: 22px;
}

The price and button use Flexbox independently as well.

Centering

The page uses Flexbox to center the card:

body {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}

Custom Fonts

The project uses @font-face to load local .ttf files instead of relying entirely on system fonts.

Transitions & Hover Effects

The card has a hover interaction that changes its shadow:

.card:hover {
    box-shadow: 0px 0px 20px 10px rgba(156, 148, 122, 0.5);
}

The project was also used to experiment with CSS transforms and card rotation.

🧠 What I Learned

This project helped reinforce several important frontend fundamentals:

Structuring a UI using semantic HTML elements

Understanding parent and child relationships in CSS

Using Flexbox for horizontal and vertical layouts

Understanding the difference between justify-content and align-items

Using gap instead of relying entirely on margins

Controlling default heading and paragraph margins

Loading custom fonts with @font-face

Styling buttons and their child elements

Using Flexbox inside a button to align an icon and text

Creating hover states with CSS

Using transitions to make UI interactions smoother

Understanding how CSS properties affect the entire component hierarchy

🚀 Running the Project

No dependencies or build tools are required.

Simply open:

index.html

in a browser.

For development, using the Live Server extension in VS Code is recommended.

📌 Future Improvements

Possible next steps for the project:

Add a proper mobile responsive layout

Use the mobile product image on smaller screens

Add a visible button hover state

Add :focus-visible styles for keyboard accessibility

Add a subtle 3D card rotation interaction

Improve semantic HTML structure

Add CSS variables for reusable colors

Match the original Frontend Mentor dimensions more precisely

Add JavaScript functionality to the Add to Cart button

📚 Challenge

Original challenge:

Frontend Mentor — Product Preview Card Component

The original challenge provided the design reference and assets. The implementation and additional styling experiments were completed as frontend practice.

👨‍💻 Author

~me ✨✨

Built as part of my journey learning HTML + CSS and frontend development.

📄 License

This project is intended primarily for learning and practice.

The original challenge design and supplied assets belong to Frontend Mentor and their respective owners.