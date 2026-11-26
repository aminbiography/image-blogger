# Image Blogger
## Digital Textile Printing, Fashion House & Apparel Design Directory

---

**live URL:** https://aminbiography.github.io/image-blogger/Index.html
  
---
 
A digital platform concept for exploring textile print designs, fashion inspiration, clothing styles, fabric patterns, and apparel-related image resources.

---

## Overview

Image Blogger is a front-end website project focused on digital textile printing and image discovery for clothing design.

The website is presented under the fsinternational.com branding and introduces a collection of image resources intended for textile printing and apparel design. Its interface includes an image search field, alphabetic navigation from A to Z, and clothing categories for women, men, and girls.

The project also includes separate About, Contact, and Donate pages, along with social media links and responsive navigation.

## Project Objective

The primary objective of this project is to develop a structured website interface for presenting and organizing digital images related to textile printing and clothing design.

The project aims to:

- Create a website interface for digital textile printing image resources.
- Organize image discovery through alphabetic navigation.
- Present clothing-related categories for different audiences.
- Provide a search interface for image discovery.
- Build navigation across multiple website pages.
- Integrate social media links and donation navigation.
- Implement responsive navigation for different screen sizes.
- Explore the practical use of HTML, CSS, Bootstrap, and JavaScript in front-end website development.

## Website Features

### 1. Header and Branding

- fsinternational.com website branding.
- Digital Print on Textile heading.
- Promotional scrolling text.
- Unlimited Images introductory label.
- Responsive website layout.

### 2. Navigation Menu

The main navigation provides access to:

- **Home:** Main image directory page.
- **About:** About page.
- **Donate:** Donation page.
- **Contact:** Contact page.

The navigation includes a responsive hamburger menu for smaller screens.

### 3. Image Search Interface

- Search input field with the placeholder "Search Images ...".
- Search button with Font Awesome search icon.
- Form configured to submit to Google.

### 4. Alphabetical Image Navigation

The website presents an A–Z navigation interface to organize image discovery alphabetically.

- Letters A through Z.
- Individual letter buttons.
- Structured alphabetical navigation layout.

### 5. Clothing Categories

The category interface presents clothing-related groups:

**Women**
- T-Shirt
- Polo Shirt
- Tank Top
- Sweater
- Sweat Shirt

**Men**
- T-Shirt
- Polo Shirt
- Tank Top
- Sweater
- Sweat Shirt

**Girls**
- T-Shirt
- Polo Shirt
- Tank Top
- Sweater
- Sweat Shirt

These categories provide a structured way to present clothing and textile design subjects.

### 6. Social Media Integration

Social media links are displayed in the header and footer.

- Facebook
- Pinterest
- Twitter

The interface uses locally stored social media icon images.

### 7. About Page

A separate About page is included with the shared website header, navigation, social media section, and footer.

### 8. Contact Page

A separate Contact page is included with the shared website layout and navigation structure.

### 9. Donate Page

A dedicated Donate page is included in the website navigation. The JavaScript donation action opens the PayPal sign-in page.

### 10. Responsive Navigation

The website uses vanilla JavaScript to toggle the responsive navigation menu.

The navigation changes its CSS class to display or hide the mobile menu.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure and content |
| CSS3 | Custom styling and layout |
| Bootstrap 5.3.1 | Responsive framework |
| Vanilla JavaScript | Navigation and window interaction |
| Font Awesome 4.7.0 | Search and navigation icons |
| Google Fonts | Heebo typography |
| Google Search | External search form destination |
| PayPal | External donation destination |

## Project Structure

```text
image-blogger/
│
├── assets/
│   ├── img/
│   │   ├── facebook.png
│   │   ├── pinterest.png
│   │   └── twitter.png
│   ├── js/
│   │   └── main.js
│   └── style.css
│
├── Index.html
├── about.html
├── contact.html
├── donate.html
└── README.md
```

## Getting Started

### Prerequisites

- A modern web browser.
- A code editor such as Visual Studio Code.
- Git (optional).

### Clone the Repository

```bash
git clone https://github.com/aminbiography/image-blogger.git
```

### Navigate to the Project Directory

```bash
cd image-blogger
```

### Run the Website

Open `Index.html` in your preferred web browser.

Alternatively, use the Live Server extension in Visual Studio Code to preview the website locally.

## Key Implementation Details

### Responsive Navigation

The `myFunction()` function controls the responsive navigation menu by changing the class name of the navigation element.

```javascript
function myFunction() {
    var x = document.getElementById("myTopnav");

    if (x.className === "topnav") {
        x.className += " responsive";
    } else {
        x.className = "topnav";
    }
}
```

### Donation Navigation

The `openWin()` function opens the PayPal sign-in page in a new browser window.

```javascript
function openWin() {
    window.open("https://www.paypal.com/signin");
}
```

## External Resources

The project references the following external resources:

- **Bootstrap CSS and JavaScript:** Bootstrap 5.3.1 CDN.
- **Font Awesome:** Version 4.7.0 icon library.
- **Google Fonts:** Heebo font family.
- **Google Search:** External search destination.
- **PayPal:** Donation navigation destination.
- **Social Media:** Facebook, Pinterest, and Twitter.

An active internet connection is required to load externally hosted resources.

## Project Scope and Limitations

Image Blogger is a front-end website design project focused on digital textile printing image organization and presentation.

The current implementation provides website navigation, search interface elements, alphabetic navigation, clothing categories, and supporting pages.

The supplied implementation does not include:

- A connected image database.
- A dynamically populated image gallery.
- Functional filtering by alphabet or clothing category.
- A dedicated image upload system.
- User registration or authentication.
- Backend image management.
- Online payment processing or donation management.

The alphabetic and clothing category links are interface elements with placeholder destinations in the current implementation. The search form is configured to submit to Google rather than a dedicated image database.

## Live Demo

Explore the published website:

[**Image Blogger – Live Website**](https://aminbiography.github.io/image-blogger/Index.html)

## GitHub Repository

[**aminbiography/image-blogger**](https://github.com/aminbiography/image-blogger)

## Author

**Mohammad Aminul Islam**

- GitHub: [@aminbiography](https://github.com/aminbiography)

## License

This project is licensed under the **MIT License**.

Copyright (c) 2026 Mohammad Aminul Islam

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

#ImageBlogger #DigitalTextilePrinting #FashionHouse #FashionDesign #ApparelDesign #ClothingDesign #TextileDesign #TextilePrinting #FabricDesign #FabricPatterns #PrintDesign #FashionInspiration #FashionTrends #FashionIndustry #GarmentDesign #TShirtDesign #PoloShirtDesign #SweatshirtDesign #TankTopDesign #SweaterDesign #WomensFashion #MensFashion #GirlsFashion #TextilePatterns #DigitalFashion #FashionDirectory #ImageDirectory #DesignInspiration #CreativeDesign #MohammadAminulIslam

---
