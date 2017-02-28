In a traditional website without AJAX, when the user clicks a link or submits a form, the whole page comes crashing down, the screen flashes white and then the whole thing is rebuilt from scratch. This is _very_ wrong on many levels, but it certainly doesn't leave the user thinking that _nothing is happening_. In contrast with that when the page is loading content using AJAX the user may feel a bit confused that the page doesn't ostensibly react in any way to that big shiny button they just pressed. That's why it's a good idea to provide some kind of visual feedback to indicate that yessss, masssster, your content issss being loaded, pleasssse wait. In Nittro we call this kind of feedback a _transition_.

Transitions are simple CSS transitions and / or animations that are driven by a set of classes that Nittro applies sequentially to a set of elements. These elements are selected when a link is clicked or a form is submitted by looking at the link or form's `data-transition` attribute. If this attribute isn't present, Nittro instead looks for elements that match the ([[configurable|Controlling Nittro behaviour]]) default selector `.nittro-transition-auto`. (Note that you can also _disable_ any transitions by specifying `data-transition="false"`.)

There is a couple of transitions built-in that you can use out of the box, or at least get an inspiration from. These are applied by adding the appropriate `nittro-transition-*` class to the element you want to transition (note that you still need to add the `nittro-transition-auto` class if you want the element to be transitioned by default). Here they are:

#### `nittro-transition-fade`

Fades the element out, then back in.

#### `nittro-transition-slide`

Fades the element out while sliding it slightly to the left, then fades it back in while sliding it slightly from the right.

#### `nittro-transition-dim`

Applies a dark semi-transparent overlay over the element.

#### `nittro-transition-bar`

Displays a thin red line mimicking a progress bar along the top edge of the element (think Github or YouTube). When this transition is applied to the `<body>` element the line is fixed to the top edge of the window instead of the top edge of the element itself.