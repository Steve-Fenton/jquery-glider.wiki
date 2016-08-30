Slides have the following states, in this order...

1. Arriving
2. Selected
3. Leaving

You can subscribe to all of these states using the events below. The slide events are all passed three arguments.

 - `e` the event object
 - `glider` the glider object
 - `slide` the slide that is changing state

## gliderSlideArriving

This event fires when a slide is marked for arriving.

    $window.on('gliderSlideArriving', function(e, glider, slide) {
        console.log('Arriving: ' + glider.id + ' : ' + slide.text());
    });

## gliderSlideSelected

This event fires when a slide has come into view.

    $window.on('gliderSlideSelected', function(e, glider, slide) {
        console.log('Selected: ' + glider.id + ' : ' + slide.text());
    });

## gliderSlideLeaving

This event fires when a slide is marked as leaving.

    $window.on('gliderSlideLeaving', function(e, glider, slide) {
        console.log('Leaving: ' + glider.id + ' : ' + slide.text());
    });

## gliderResizeDone

This event is despatched once per page and triggers resizing of all gliders on the page. This event de-bounces the normal resize event, requiring a pause in resizing before triggering (and therefore reducing the amount of work queued on the event loop as part of resizing).

You can listen to it too if you like.

    $window.on('gliderResizeDone', function () {
        console.log('Page has been resized');
    });