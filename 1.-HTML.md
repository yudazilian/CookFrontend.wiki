# Introduction to HTML

HTML is the abbreviation of **HyperText Markup Language**. It is the standard markup language to build the web pages; in other words, a language designed for browsers to read and render the elements to visible. 

The appearance of the plain of html elements are boring. To make them look better, there is a tool called **Cascade Style Sheet** which allows you to style the elements whatever you want.

The current version of HTML is 5 which was completed in October, 2014. The previous version, HTML 4, was released on 1997, almost 20 years old. 

The HTML 5 has much more advanced features than HTML4. Richer Markups, Powerful APIs, a potential candidate for cross-platform mobile applications... Those features truly make HTML5 an glamorous tools for making web applications.

To see further information about HTML5, please click [here](https://en.wikipedia.org/wiki/HTML5) to read more information. 

# HTML Markup

## Markup

HTML consists of Markups which make it a markup language. The HTML Markup has several crucial components, including **tags**, **tags' attributes**,  **character-based data types**, **character references** and **entity references**. There is the document type declaration component which triggers standards mode rendering. (<!DOCTYPE html> is the most famous one for triggering the browsers to render HTML5.)

    
    <tag attribute="value">tag's content</tag>
    

The above one is how we describe a tag and its attributes. The tag syntax, however, will be   

HTML Markup has nested structure as an example below:

    
    <!DOCTYPE html> <-- Document type declaration -->
    <html>
      <head>
        <title>This is a title</title>
      </head>
      <body>
        <p>The born of my first web page</p>
      </body>
    </html>
    
From the above HTML document, we see a **Document Type Declaration** tells the browser that this HTML is made of HTML5.

Besides the <!DOCTYPE html>, The html tag starts at `<html>` and end at `</html>`. Elements inside it are all included in the html tag which also called being nested. Likewise, the title tag is nested in the `<head></head>`, the p tag is nested in the `<body></body>`.

Elements who nest others are called **parent** of the those nested; elements who are nested are called children of the nesting.

Nest structure not only shows the inheritance relation between tags but also defines the coding style for HTML. 
We will indent the tags with **tab** key according to the number of the parents they have. If it owns a parent, we indent it with 1 tag indentation at its beginning; if it owns two, we give it two and so forth.


### Elements

From the view of the markup language, tag is a syntax. But from the view of the browsers, tag indicates an element allowing them to style it with Cascade Style Sheet or script it with Javascript.

There are lots of elements we can use. We can divide them into three different levels. 

  * Basic
  * Intermediate
  * Advanced 

#### HTML Basic Elements

In this section, we will introduce those elements:

  * Title
  * Paragraph
  * Headings
  * Lists
  * Link
  * Images
  * Table
  * Form
  * Applications

##### Title

    <head>
        <title>This is a title</html>
    </head>
    <body>
        ....
    </body>

The head element is before the body element. The head contains the **about** information of the page; in contrast, the body contains the **information** page wants to display.

Element title is always inside the head element. It is charge with displaying the title of the web page. There are lots of about stuff you can add between head tags. But the title is the most important one everyone should not forget.

With a defined title element, you can see the title's content on the browsers' page tab. (See the picture below) 

![title](https://raw.githubusercontent.com/yudazilian/CookFrontend/develop/pics/Screen%20Shot%202015-06-23%20at%201.11.03%20PM.png)

##### Paragraph

`<p>paragraph</p>` helps to group the content into different paragraphs. What does than mean? Let's see the example code. 

An Example code:

    <!DOCTYPE html>
    <html>
        <head>
	    <title>This is a title</title>
        </head>
        <body>
	    The born of my first web page.
	    It's a hard work.
        </body>
    </html>

We expect the text can be separated into two paragraphs with a line-break. However, here is the true fact.

![fact](https://raw.githubusercontent.com/yudazilian/CookFrontend/develop/pics/Screen%20Shot%202015-06-23%20at%201.33.52%20PM.png)

What's happening? Well, the browser don't take any notices about the spaces and line spaces. (Only a space between words is noticed by browsers.)

Use `<p>text</p>` to solve the problem.
    
    <!DOCTYPE html>
    <html>
        <head>
	    <title>This is a title</title>
        </head>
        <body>
            <p>The born of my first web page.</p>
            <p>It's a hard work.</p>
        </body>
    </html>
    
Here come's the new result:

![Fixed Fact](https://raw.githubusercontent.com/yudazilian/CookFrontend/develop/pics/Screen%20Shot%202015-06-23%20at%201.45.50%20PM.png)

What if I just want to make a line-break? Well, adding an `<br>`tag might be reach your demand.

    
    <!DOCTYPE html>
    <html>
        <head>
	    <title>This is a title</title>
        </head>
        <body>
	    The born of my first web page.<br>
	    It's a hard work.
        </body>
    </html>
    
View the affect: 

![With br](https://raw.githubusercontent.com/yudazilian/CookFrontend/develop/pics/Screen%20Shot%202015-06-23%20at%202.08.22%20PM.png)

If I building a web page is really a hard work and I want to emphasize it to others. How can I do?
The `<em>` and `<strong>`tags might fulfill your need. The differences is `<em>` emphasizes content with _italic_ and `<strong>` emphasizes content with **bold** type.
    
    <!DOCTYPE html>
    <html>
        <head>
            <title>This is a title</title>
        </head>
        <body>
            The born of my <em>first web page</em>.
            It's a <strong>hard work</strong>.
        </body>
    </html>
    
Build a web page is truly a hard work.

![pic](https://raw.githubusercontent.com/yudazilian/CookFrontend/develop/pics/Screen%20Shot%202015-06-23%20at%202.20.38%20PM.png)

##### Headings

Heading are often used for marking the title of the articles or paragraphs. There are 6 types for heading: `<h6>..</h6>` `<h5>...</h5>` `<h4>...</h4>` `<h3>...</h3>` `<h2>...</h2>` `<h1>...</h1>`. The bigger the heading number, the smaller its font-size be.

    <!DOCTYPE html>
    <html>
        <head>
	    <title>About heading</title>
        </head>
        <body>
	    <h6>I am h6</h6>
	    <h5>I am h5</h5>
	    <h4>I am h4</h4>
	    <h3>I am h3</h3>
	    <h2>I am h2</h2>	
	    <h1>I am h1</h1>
        </body>
    </html>
    
See the result:

![Result](https://raw.githubusercontent.com/yudazilian/CookFrontend/develop/pics/Screen%20Shot%202015-06-23%20at%202.36.53%20PM.png)

##### List

HTML also provides two ways two do listing, one is `<ol>` and the other is `<ul>`. The `<ol>` is an ordered list which serializing the item with numbers or characters. The other one `<ul>` is an unordered list. The items of the list are marked with `<li>` tag.

An example snippet for an ordered list:
    
    <!DOCTYPE html>
    <html>
        <head>
            <title>About heading</title>
        </head>
        <body>
            <ol>
                <li>Item 1</li>
                <li>Item 2</li>
                <li>Item 3</li>
                <li>Item 4</li>	
            </ol>
        </body>
    </html>
    
Display an ordered list:

![Result](https://raw.githubusercontent.com/yudazilian/CookFrontend/develop/pics/Screen%20Shot%202015-06-23%20at%202.53.43%20PM.png)

An example snippet for an unordered list:

    
    <!DOCTYPE html>
    <html>
        <head>
            <title>About heading</title>
        </head>
        <body>
            <ol>
                <li>Item 1</li>
                <li>Item 2</li>
                <li>Item 3</li>
                <li>Item 4</li>	
            </ol>
        </body>
    </html>
    
Check the unorder result:

![Results](https://github.com/yudazilian/CookFrontend/blob/develop/pics/Screen%20Shot%202015-06-23%20at%203.01.45%20PM.png)

List can contains another list too. Just put the whole children list into a list item of parent list.
    
    <!DOCTYPE html>
    <html>
        <head>
            <title>About heading</title>
        </head>
        <body>
            <ul>
                <li>
                    <ol>
                        <li>Item 1</li>
                        <li>Item 2</li>
                        <li>Item 3</li>
                    </ol>
                </li>
                <li>
                    <ol>
                        <li>Item 1</li>
                        <li>Item 2</li>
                        <li>Item 3</li>
                    </ol>
                </li>
            </ul>
        </body>
    </html>
    
The result of the nested list.

![Result](https://raw.githubusercontent.com/yudazilian/CookFrontend/develop/pics/Screen%20Shot%202015-06-23%20at%203.11.27%20PM.png)


##### Links

In HTML, we use anchor tags `<a>` to build the links on the page. 

When we set up an anchor tag to link our resources, we will define the destination in the anchor's href attribute and write the description about the link in the a tag.

    
    <!DOCTYPE html>
    <html>
        <head>
            <title>About heading</title>
        </head>
        <body>
            <a href="http://www.google.com">Google</a>
        </body>
    </html>
    
![Result](https://raw.githubusercontent.com/yudazilian/CookFrontend/develop/pics/Screen%20Shot%202015-06-23%20at%204.55.26%20PM.png)

A link does not have to link to the URL resource. It can link to any file anywhere on the web with absolute path or relative path.

    
    <!DOCTYPE html>
    <html>
        <head>
            <title>About heading</title>
        </head>
        <body>
            <a href="p.html">p</a>
        </body>
    </html>
    
When you click the p, the browser will redirect to the p.html in the folder.

##### image

`<img src="path-img" width="img width pixels" height="img height pixels" alt="img description" />`

The img tag is to catch the image from the defined source on the web page. 

The src attribute tells the browser where to find the image. The value of the src can be absolute, or relative. 

The width and height attributes are necessary. Otherwise the browser will tend to calculate the size as the image loads, instead of when the page loads, which will cause the discomfort when users reading the page. (See the below example snippet and result)

    
    <!DOCTYPE html>
    <html>
        <head>
            <title>About heading</title>
        </head>
        <body>
            <img src="https://www.google.com/images/srpr/logo11w.png" width="100px" height="100px" alt="google"/>
            <img src="https://www.google.com/images/srpr/" width="100px" height="100px" alt="google failed"/>
        </body>
    </html>
    

![result](https://raw.githubusercontent.com/yudazilian/CookFrontend/develop/pics/Screen%20Shot%202015-06-23%20at%205.29.38%20PM.png)

The alt attribute is the alternative description which will display if the image is not loaded successfully.

The img element does not enclose any content, **no closing tag** is required.

What kinds of image formats are acceptable for browsers? There are lots of images formats but only three types are commonly used: jpeg (Typically used by photos), gif ( 256 colors only but maintains the original color well and allows transparent pixels) and png (a advanced version for gif, has 16 million colors and allows transparent, not supported by the older browsers).

From my experience though, only jpeg and png are practical.

#### HTML Intermediate Elements

#### HTML Advance Elements