# Markdown Cheatsheet

## Italics and Bold
_Italics_: surround with _underscores_ \_like this\_

**Bold**: surround with **double asterisks** \*\*like this\*\*

Make text both _**Italics**_ and **_Bold_** using both in either order, such as \*\*\_this\_\*\* or \_\*\*this\*\*\_

## Headers: 

Prefix header line with same number of hashmarks as desired size, like \# this or \#\# this

# Header 1

## Header 2

### Header 3

#### Header 4

##### Header 5

###### Header 6

### Other inline styles can _exist_ in the header line!

## Links and Images

For an Inline Link, surround the link text in square brackets and the address in parentheses, like \[this\](www.site.com)  
[My Portfolio](https://jakebrowning90.github.io/personal-portfolio-3/)

[Link text can also have **inline styles**](www.google.com)
#### and be in a [header](www.google.com)

Reference Link: Wrap the link text and the variable _each_ in square brackets, and define the variable further down the doc with a colon like this   
\[text\]\[tag\]  
\[tag\]: address

[Here's link 1][first link]

[Now link 2][second link]

[And back to link 1][first link]

[first link]: www.google.com    
[second link]: www.wikipedia.com

Images: the same way as Links. For inline links, precede the square brackets with an exclamation mark. The square brackets will contain alt text, the parentheses contain the image address.  
!\[Alt text\](Address)

![A tiger](https://upload.wikimedia.org/wikipedia/commons/5/56/Tiger.50.jpg)

For reference links, use an exclamation mark, square brackets around the alt text, and square brackets around the image tag. Define the image tag further down the doc with a colon and address.  
!\[Alt text\]\[tag\]  
\[tag\]: address

![A male Malabar Parakeet][Parakeet]
![Leopard in Kabini][Leopard]

[Parakeet]: https://upload.wikimedia.org/wikipedia/commons/7/71/2005-malabar-parkeet-p.jpg
[Leopard]: https://upload.wikimedia.org/wikipedia/commons/9/94/2007-kabini-leopard.jpg

## Blockquotes

Preface the target text with a greater-than caret (>)

>"We the People of the United States, in order to form a more perfect Union, establish Justice, insure domestic Tranquility, provide for the common defence, promote the general Welfare, and secure the Blessings of Liberty to ourselves and our Posterity, do ordain and establish this Constitution for the United States of America."

Use a caret before each paragraph and blank line to split the blockquote into multiple paragraphs.

\>"Hello"  
\>  
\>"Goodbye"

Blockquotes can also contain inline styles

>**VADER**: "When I left you, I was but the learner. Now, _I_ am the master."
>
>**OBI-WAN**: "Only a master of _evil_, Darth."

## Lists

For unordered, preface each item with an asterisk and space, and on its own line, like so:   
\* Item  
\* Item  
\* Item

* Syrup
* Fruit
* Oatmeal

For ordered, use a number and full stop followed by a space, each on its own line. You can also use \ before the \. to escape if you need to start your item with a number and full stop.

1. Put your right foot in
2. Take your right foot out
3. Put your right foot in again
4. Shake it all about

You can also use inline styles in lists.

* Azalea (_Ericaceae Rhododendron_)
* Chrysanthemum (_Anthemideae Chrysanthemum_)
* Dahlia (_Coreopsideae Dahlia_)

For nested lists, the nested asterisks need a single indent more than its parent.

* Ostrich
    * Bird
    * Lives in Africa
    * is flightless
* Capybara
    * Mammal
    * Lives in South America
    * is semi-aquatic

Single indent paragraphs and blockquotes to nest them in lists, too!

## Paragraphs

Start a new line (soft break) by using a **double space** or a \<br> HTML element after your breakpoint. The textlines can be on the same or sequential lines.

An old silent pond<br>
A frog jumps into the pond—  
Splash! Silence again.  

Start a new paragraph (hard break) with the 2 Enter keystrokes.

## Code Block

Indent code blocks 1 tab or 4 spaces. Double that if in a list.

    <html>
        <head>
            <title>Hello</title>
        </head>

1. Read this code:

        <html>
          <head>
            <title>World</title>
          </head>
## Escape

Use a backslack (\\) in front of a character display it insteat of using as markdown!

Made using lessons from [markdowntutorial.com](https://www.markdowntutorial.com/) and [The Markdown Guide](https://www.markdownguide.org/)