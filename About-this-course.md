## About this course

This course is for beginners who find traditional web development courses too technical, intimidating, complicated or overwhelming. We’ll take you through the basics of HTML, CSS and JavaScript in a simple, hands-on way, without all the heavy technical jargon. We’ve left out some of the more advanced stuff because, honestly, you don’t need them right now. Instead, we’ll focus on building skills step by step, so you can start creating a website right away. 

We'll be using the wiki and a simple powerpoint. Feel free to keep the wiki open as a reference or just follow the powerpoint and refer back to the wiki when you need to, for example during the short exercises.

By the end of the course, you’ll not only have the tools to make cool things online, but you’ll also feel confident enough to dive into more advanced courses and continue building your web development skills.

## Lesson 1: HTML, CSS and JS

So what are HTML, CSS and JavaScript? Well, put simply...

-   **HTML**: Provides the structure and content of your website (eg, text, images and basic layout).
-   **CSS**: Styles your  website, controlling appearance (eg, colors, fonts and spacing).
-   **JavaScript**: Adds interactivity and dynamic behavior (eg, browser interaction, handling button clicks, animations and data updates).

Together, they create functional, styled, and interactive websites. So let's get started with HTML...

##  Introduction to HTML
Let's get some definitions out of the way...
-   HTML is HyperText Markup Language:
	- Text that you can link to other pages or other pieces of text **and** 
	- Mark up using tags to define how the text should appear
- HTML describes the structure of web pages
- HTML consists of a series of elements like headings, images and paragraphs

### Structure of an HTML document
Let's quickly look at a simple HTML page. We'll go into more detail in the next lesson but for the moment just appreciate the structure.
```html
<!DOCTYPE html>
<html lang="en">
  
  <head>
    <title>This is the title of the page</title>
  </head>
  
  <body>
	<!--This is a comment and not displayed in the browser-->
    <h1>My summer holiday</h1>    
    <p>
      Last year I went to <strong>Lagos</strong> in June.
    </p>
    <h2>My days out</h2>
    <p>A kayak expedition to see the limestone cliffs and hidden sea caves.</p>
    <p>Explore the old town on foot.</p>
  </body>
</html>
```
### Structure diagram
Stripping this back to the absolute basics we have the following:
![enter image description here](https://github.com/hipsterpriest/WebDev-Gfx/blob/main/HTMLstructure.JPG?raw=true)

We shall revisit this in the next lesson but to get quickly into some coding, we need to look at some tools.

### Tools needed: simple text editor, browser preview

We will be using **codesandbox** to build our webpages. It's a very powerful dev tool that runs in the browser but we will be using only the basic features so don't be overwhelmed by the advanced options and tools available.

Let's have a look at it:  [codesandbox.io](https://codesandbox.io)

Notice that the preview automatically displays `index.html` by default.

Now, over to you to:
-   Sign in to CodeSandbox with your Google or Apple identity
-   Create a Sandbox
-   Choose HTML + CSS Sandbox

You can refer to Lesson 1 - Tools, for a more detailed look at CodeSandbox.

### Exercise 
Copy the HTML code above into your editor and play around with the content for five mins and get used to the interface. 

Change the title, duplicate the headings, paragraphs and add more text. Save your file and make sure the changes you see are immediate. 

Don't worry about perfection or mistakes, just get used to the editor. We'll look more closely at the actual HTML shortly.



