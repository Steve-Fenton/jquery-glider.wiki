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