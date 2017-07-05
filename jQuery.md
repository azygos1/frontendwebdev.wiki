## Intro

jQuery is a cross-platform JavaScript library designed to simplify the client-side scripting of HTML. jQuery, at its core, is a Document Object Model (DOM) manipulation library. The DOM is a tree-structure representation of all the elements of a Web page. jQuery simplifies the syntax for finding, selecting, and manipulating these DOM elements. For example, jQuery can be used for: 
- finding an element in the document with a certain property (e.g. all elements with an h1 tag), 
- changing one or more of its attributes (e.g. color, visibility), or 
- making it respond to an event (e.g. a mouse click).

The Document Object Model (DOM) is a cross-platform and language-independent application programming interface that treats an HTML, XHTML, or XML document as a tree structure wherein each node is an object representing a part of the document. The objects can be manipulated programmatically and any visible changes occurring as a result may then be reflected in the display of the document.

![The DOM](https://upload.wikimedia.org/wikipedia/commons/thumb/5/5a/DOM-model.svg/428px-DOM-model.svg.png)

The Document Object Model makes it easier for the programmer to imagine the HTML documents he's working on, too. I'm seeing this for the first time and it seems very logical and straightforward.

### A note for the basics and targeting elements by type

A `<script>` tag is where you would type your JS or jQuery code directly into the HTML document, although a separate .js file is recommended for better documentation and code readability.

`$(document).ready(function() {});` is something you'll always need to write. It runs jQuery only after the website document is loaded. **Any function** called inside the document ready function will be executed once the website is loaded into your web browser.
So, for example:

```
<script>
  $(document).ready(function() {
    $("button").addClass("animated bounce");
  });
</script>
```

You can see that the button(s) on our website will do the animated bounce once the website is loaded. Let's talk about the inner function for a moment. What jQuery basically does is that it assigns a new CSS class to our button(s) _from there_, without us needing to edit the HTML/CSS code manually. The addClass jQuery function does that. Animated bounce is the name of the class we are specifying. 
For this specific case, the animated bounce class is inside the Animate.css library, so don't forget to include the libraries you need, or else it won't work!

### Targeting elements by class or id

Same as targeting all elements, for class you just need the dot before the name of the class, i.e. `$(".someclass").addClass("...");` and for ids you add the `#`. 

### Removing classes from elements

Done the same, just with a `removeClass` function.

### _Changing_ the CSS of an element

The `.css()` function does that. For example `$("#target1").css("color", "blue");` changes the color of this element to blue.

Note that the declarations are separated by commas and in their own quotes.

### Disabling elements

It's done with the `.prop()` function, which is essentially for editing the properties of elements.
`$("button").prop("disabled", true);` this disables all buttons on the page.

### Changing HTML elements and their text content

jQuery has a function called `.html()` that lets you add HTML tags and text within an element. Any content previously within the element will be completely replaced with the content you provide using this function.

Here's how you would rewrite and emphasize the text of an h3 heading:
`$("h3").html("<em>Title</em>");`

jQuery also has a similar function called `.text()` that only alters text without adding tags. In other words, this function will not evaluate any HTML tags passed to it, but will instead treat it as the text you want to replace the existing content with.

### Removing elements

The function `.remove()` does that. For example, the following code removes the element with the id target4:
```
$("#target4").remove();
```

Note that the remove functions took no parameters.

### Moving, copying elements and function chaining

`.appendTo()` moves an element from one HTML element to another (div). `$("#target2").appendTo("#right-well");` is an example of this.

`.clone()` copies an element, but in order for you to paste it somewhere else, you need to use the `.appendTo()` function along with it (**function chaining*):
```
$("#target4").clone().appendTo("#div2");
```

### Accessing the parent and children elements

Using the `.parent()` function, you can access the parent of an element without excplicitly knowing its name or type.
Here's an example of how you would use the parent() function if you wanted to give the parent element of the leftdiv element a background color of blue:

```
$("#leftdiv").parent().css("background-color", "blue");
```

Same with the children (the change affects _all_ the children elements):

```
$("leftdiv").children().css("color", "red");
```

#### Changing a specific (the nth) child:

jQuery uses CSS Selectors to target elements. target:nth-child(n) css selector allows you to select all the nth elements with the target class or element type.

```
$(".classname:nth-child(3)").addClass("animated bounce");
```
This modifies the **third child**. Note that `nth-child` takes an argument (number) that specifies the order number of the child you want to modify.

#### Changing every second (odd or even) child

Just use `$(".target:odd")` or `$(".target:even")`.

**_Note that jQuery is zero-indexed, meaning that, counter-intuitively, :odd selects the second element, fourth element, and so on._**

### Modifying the entire page

If you target the `body` element with jQuery, you can make the entire page fade, or do anything you like! Although I don't know the practical use of it, but there probably is one!


