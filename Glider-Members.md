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



