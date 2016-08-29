The jQuery Glider plugin was written due to poor localization support in other offerings (there are a lot of sliders for jQuery!).

## Features

 - Auto sizes based on the existing CSS
 - Resizes and re-positions when the viewport changes
 - LTR and RTL text support (ordering, controls, and animation direction)
 - Autoplay (with auto-stop when user interacts)

## Quick Start

You'll need jQuery, and the glider.js script and CSS.

To get going using the default options, you just need a container with a list, like this:

    <!-- in your head -->
    <link rel="stylesheet" href="glider.css" />

    <!-- your content -->
    <div class="slide">
        <ul>
            <li>One</li>
            <li>Two</li>
            <li>Three</li>
        </ul>
    </div>

    <!-- at the end of your body -->
    <script src="jquery.min.js"></script>
    <script src="glider.js"></script>
    <script>
        var gliders = $('.slide').glider();	
    </script>

Glider doesn't mind what you put in your list, or how you style it. It will take care of turning it into a content slider.

## Attributes

You can customise behaviour using HTML attributes on your container element. You can use any combination of these attributes.

### Right to Left

Just add the standard `rtl` attribute:

    <div class="slide" dir="rtl">

### Autoplay

Add the custom autoplay attribute:

    <div class="slide" data-glider-autoplay>

Or:

    <div class="slide" data-glider-autoplay="true">

### Controls

If the control attribute is present, controls will be shown:

    <div class="slide" data-glider-controls>

If the links attribute is present, links to each slide will be shown:

    <div class="slide" data-glider-links>

You can also specify the position for the controls and links:

    <div class="slide" data-glider-controls="glider-top">

Valid values are:

 - glider-top
 - glider-middle
 - glider-bottom

## Glider Methods

You can obtain the slider when you first call the plugin, as a slider object is returned for each element that has been transformed into a slider:

    var sliders = $('.slide').glider();

If you aren't using a list, you can specify the elements to use in place of the list, and list items:

    var sliders = $('.slide').glider({ list: 'ul', item: 'li' });

Any jQuery selector is acceptable for the list and item.

### Change Slide

You can change the slide using the following methods:

    var sliders = $('.slide').glider();

    var slider = sliders[0];

    // Move forward one slide
    slider.next();

    // Move back one slide
    slider.back();

    // Move to a specific slide
    slider.goto(0);

### Get Controls

You can obtain ready-to-use controls from the slider to place elsewhere on the page. They come ready-bound with events and can be styled and placed however and wherever you like.

The next and back controls take a class name (you can pass an empty string if you don't want to give it a class name) and the content of the button, which can be text or HTML.

    var backControl = slider.getBackControl('class-name', 'Back');
    var nextControl = slider.getNextControl('class-name', 'Next');

The link control has links for each slide. You pass a class name (or empty string) and a function that returns the contents of the item. The function will be passed the slide index. The content can be text or HTML.

    var linkControl = slider.getLinkControl('class-name', function (idx) { return idx + 1; });

## Glider Properties

### id

A page-unique id for a glider. Allows you to link the container element back to the glider object via the `data-glider-id` attribute.

    glider.id

### container

A jQuery object for the container element.

   glider.container

### list

A jQuery object for the list element.

    glider.list

### items

A jQuery collection for the list items.

    glider.items

### currentSlide

The index of the current slide.

    glider.currentSlide

### autoplay

Whether the glider is set to autoplay.

    glider.autoplay

### interval

The time in milliseconds between slides.

    glider.interval



