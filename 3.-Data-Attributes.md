You can customise behaviour using HTML attributes on your container element. You can use any combination of these attributes.

### Right to Left

Just add the standard `rtl` attribute:

    <div class="slide" dir="rtl">

### Autoplay

Add the custom autoplay attribute:

    <div class="slide" data-glider-autoplay>

Or:

    <div class="slide" data-glider-autoplay="true">

### Multiple Slides

You can show more than one slide at a time. You can either specify the number of slides, or the width for slides (in % or px).

To show two slides at a time, you can use:

    <div class="slide" data-glider-multiple="2">

To show each slide at 40% width, you can use:

    <div class="slide" data-glider-multiple="40%">

To show each slide at 500px width, you can use:

    <div class="slide" data-glider-multiple="500px">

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