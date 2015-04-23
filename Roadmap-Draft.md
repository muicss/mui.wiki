# The Road to 1.0 (draft)

## Introduction

Our goal with MUI is to create a lightweight framework for sites that follow Google’s Material Design guidelines. Since Material Design is an evolving standard, we’ve chosen to focus our energy on a set of core Material Design elements that have wide adoption and have reached some level of design stability. We’re striving to create a framework that’s as beautiful on the outside as it is well organized and fun to use on the inside.

The following are our areas of focus as we move towards version 1.0.

## Platforms and Technologies

One of our most important goals as we move towards version 1.0 is to provide support across all major platforms and technologies (Web, Email, React, iOS, Android, WebComponents). We already have support for Web and Email, and we’re actively looking for developers who can help us with React, iOS, Android and WebComponents.

* [ ] ReactJS
* [ ] iOS
* [ ] Android
* [ ] WebComponents

Another goal for version 1.0 is to add support for IE8+ to the CSS/JS library. Currently MUI uses CSS animations to detect post-pageload DOM additions which aren’t available in IE8 and IE9. We would like to support IE8 and IE9 by providing access to a lower level API that developers can use to attach JavaScript handlers to new elements.

* [ ] Support for IE8+

## Core Features

We would like to support a set of core Material Design elements that have wide adoption and have reached some level of design stability. The following features still need to be implemented in MUI:

* [ ] &lt;select&gt; box
* [ ] Form validation messages

## Unit Test Coverage

We would like to expand our end-to-end coverage so that MUI UI elements are well tested in the browser. Currently we’re using Mocha for unit tests but there may be better options for unit testing.

* [ ] Test dropdown.js
* [ ] Test forms.js
* [ ] Test overlay.js
* [ ] Test ripple.js
* [ ] Test tabs.js

## Design Tools
Many developers and designers use design tools such as Sketch, Illustrator, Photoshop and Omnigraffle to help them in the development process. We would like to provide component libraries for the most popular design tools.

* [x] Sketch
* [ ] Illustrator
* [ ] Photoshop
* [ ] Omnigraffle 

## Recipes and plugins

In order to support higher-level UI elements (e.g. sliding sidenav) and other Material Design features (e.g. animated checkboxes) we would like to provide a plugin architecture and recipe gallery that developers can use to copy-paste code into their projects. Our model for how this could be done is Flask’s plugin architecture and code recipe site.

* [ ] Plugin API
* [ ] Add recipe gallery to muicss.com

The following Material Design components should be included in the recipe gallery:

* [ ] Animated checkboxes and radio buttons
* [ ] Datepicker
* [ ] Sliding sidenav

## Product Gallery

To encourage wider adoption of MUI and to give developers some design inspiration we would like to provide a gallery of sites and apps that use MUI in production.

* [ ] Add product gallery to muicss.com

## Closing Thoughts

We believe that the current generation of CSS frameworks can be *broadly* placed into one of four categories based on their design influence and feature list:

```
                     Apple            Google
               |----------------|----------------|
               |                |                |
               |                |                |
Fully-featured |                |                |
               |                |                |
               |                |                |
               |----------------|----------------|
               |                |                |
               |                |                |
Lightweight    |                |                |
               |                |                |
               |                |                |
               |----------------|----------------|
```

Currently, MUI is the only Google-inspired lightweight framework so we think we have a chance to build a framework that will be heavily used by a large percentage of the web. We hope you’re as excited about the future of MUI as we are!