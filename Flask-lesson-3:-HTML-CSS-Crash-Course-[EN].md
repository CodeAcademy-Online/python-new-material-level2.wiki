# HTML/CSS Crash Course 

## What is HTML?

HTML is the standard markup language for creating web pages and web applications. It provides the structure and content of a webpage.

**Basic HTML Structure:**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Title of the Page</title>
</head>
<body>
    <!-- Content goes here -->
</body>
</html>
```

`<!DOCTYPE html>`: Declares the document type and version of HTML being used.

`<html>`: Defines the root element of the HTML document.

`<head>`: Contains meta-information about the HTML document, such as character set, viewport settings, and page title.

`<meta charset="UTF-8">`: Specifies the character encoding for the document (UTF-8 supports most characters worldwide).

`<meta name="viewport" content="width=device-width, initial-scale=1.0">`: Sets the viewport width to the device width and initial zoom level to 1.0.

`<title>`: Sets the title of the webpage, displayed in the browser's title bar or tab.

`<body>`: The `<body>` element in HTML represents the content of the webpage that is visible to the user. It contains all the text, images, links, and other elements that are displayed in the browser window

### Basic Structure of the Body Section
```
<body>
    <header>
        <h1>Header Content</h1>
        <nav>
            <ul>
                <li><a href="#">Home</a></li>
                <li><a href="#">About</a></li>
                <li><a href="#">Contact</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <article>
            <h2>Article Title</h2>
            <p>Article content goes here...</p>
        </article>

        <section>
            <h2>Section Title</h2>
            <p>Section content goes here...</p>
        </section>
    </main>

    <footer>
        <p>&copy; 2024 My Website</p>
    </footer>
</body>
```

**HTML Elements used in the Body Section:**

Paragraph `<p>`:

The `<p>` element represents a paragraph of text.

It is used to group and define blocks of text content.

Example:

Heading `<h1>` to `<h6>`: The `<h1>` to `<h6>` elements represent headings of different levels. `<h1>` is the highest level (most important), and `<h6>` is the lowest level (least important). They are used to structure and organize the content of the webpage, with `<h1>` typically used for main headings and `<h2>` to `<h6>` for subheadings.

Unordered List `<ul>` and List Item `<li>`: The `<ul>` element represents an unordered list, typically a bulleted list. The `<li>` element represents each item in the list. Multiple `<li>` elements are nested within the `<ul>` element to create the list items

These elements help structure and present the content of a webpage in a readable and organized manner. The `<p>` element is used for paragraphs of text, `<h1>` to `<h6>` for headings of different levels, and `<ul>` with `<li>` for creating lists, which can be useful for navigation menus, content summaries, or other types of structured information.

### Other elements:

`<header>:` Typically contains introductory content or navigation links at the top of the webpage.

`<nav>`: Represents a navigation menu, often containing a list of links to other pages or sections within the website.

`<main>`: Contains the main content of the webpage, such as articles, blog posts, or product listings.

`<article>`: Represents an independent piece of content that can stand alone, such as a blog post or news article.

`<section>`: Defines a section of content within the webpage, often used to group related content together.

`<footer>`: Contains footer content, such as copyright information, contact details, or links to related pages.

## What is CSS?

CSS is a style sheet language used to define the presentation and layout of HTML documents. It allows developers to control the appearance of web pages, including elements such as text, colors, fonts, spacing, and more.

## Basic CSS Syntax:

```
/* Comments in CSS start with a slash and asterisk, and end with an asterisk and slash */

/* Selectors target HTML elements */
body {
    font-family: Arial, sans-serif; /* Applying font styles */
    background-color: #f0f0f0; /* Setting background color */
}

h1 {
    color: blue; /* Changing text color */
    text-align: center; /* Aligning text */
}
```

**Selectors**: Used to target HTML elements for styling.

**Properties**: Define the visual characteristics of the selected elements (e.g., color, font-size, margin).

**Values**: Specify the settings for each property (e.g., color name, font-family, pixel values).

## How to Add CSS:

There are three main ways to add CSS to an HTML document:

**Inline CSS**: Directly applying styles to individual HTML elements using the style attribute.

```<p style="color: red; font-size: 16px;">This is a paragraph with inline styles.</p>```

**Internal CSS**: Defining styles within the HTML document using the <style> element in the <head> section.

```
<head>
    <style>
        p {
            color: blue;
            font-size: 14px;
        }
    </style>
</head>
```

**External CSS**: Creating a separate CSS file and linking it to the HTML document using the <link> element.

```
<head>
    <link rel="stylesheet" type="text/css" href="styles.css">
</head>
```

### Usual Usage:

Selectors: Used to target HTML elements for styling. Selectors can be element selectors, class selectors, ID selectors, attribute selectors, etc.

Properties: Define the visual characteristics of the selected elements (e.g., color, font-size, margin).

Values: Specify the settings for each property (e.g., color name, font-family, pixel values).

**Example CSS**:

```
/* Body Styles */
body {
    font-family: Arial, sans-serif;
    background-color: #f0f0f0;
    margin: 0;
    padding: 0;
}

/* Header Styles */
header {
    background-color: #333;
    color: #fff;
    padding: 20px;
    text-align: center;
}

header h1 {
    margin: 0;
}

/* Navigation Styles */
nav ul {
    list-style-type: none;
    padding: 0;
}

nav ul li {
    display: inline;
    margin-right: 20px;
}

nav ul li a {
    text-decoration: none;
    color: #fff;
}

/* Main Content Styles */
main {
    padding: 20px;
}

article, section {
    margin-bottom: 30px;
}

article h2, section h2 {
    color: #333;
}

/* Footer Styles */
footer {
    background-color: #333;
    color: #fff;
    padding: 20px;
    text-align: center;
}
```

If applying HTML from the above section with CSS from this section, you should get a website similar to this:

<img width="1649" alt="image" src="https://github.com/CodeAcademy-Online/python-new-material-level2/assets/22573801/6fa4c130-f7db-433e-afbb-55dd172e9842">

## Conclusion

HTML and CSS are fundamental technologies for web development. HTML provides the structure and content of web pages, while CSS enhances their visual appearance. By combining HTML with Flask's routing system, you can create dynamic and visually appealing web applications.

Feel free to experiment with different HTML elements and CSS properties to customize the appearance of your Flask templates!

## Exercise 1:

Create an HTML document using any text editor or IDE of your choice. Experiment with different HTML elements to create a simple webpage. Your webpage should include:

* A heading with the title of your choice.
* Several paragraphs of text describing a topic of interest to you.
* An image related to your chosen topic.
* A list containing at least three items.

## Exercise 2:

Take the HTML document created in Exercise 1 and apply CSS styles to enhance its visual appearance. Experiment with different CSS properties to customize the following aspects:

* Font styles (e.g., size, family, weight)
* Background color or image
* Text color
* Margins and padding
* Alignment of elements

## Exercise 3:

Take a look at the project we had as an example in a lesson. Can you add more features to it? Perhaps another section and etc. Feel free to experiment!
