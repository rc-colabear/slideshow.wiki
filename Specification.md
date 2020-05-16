# Overview

The slideshow app consists of set of static pages and a photo-discovery and commenting app.

## Photo discovery app 

The photo discovery app is based on Vue and accesses a photo repo hosted on Cloudinary.

### Browse Mode

When the user is in browse mode, they can control the photos viewed by activating / de-activating a set of Vuetify [v-chips](https://vuetifyjs.com/en/components/chips/) that correspond to [tagged photos in Cloudinary](https://cloudinary.com/documentation/image_upload_api_reference#tags_method). The browse page presents a set of v-chips in a search box. The user can [select and de-select the v-chips](https://codepen.io/pen/?&editable=true&editors=101=https%3A%2F%2Fvuetifyjs.com%2Fen%2Fcomponents%2Fchips%2F), and when they do the body of the page will refresh with results corresponding to the Cloudinary tags that are now active.

On the browse page, the user has the choice, via a [navigation drawer](https://vuetifyjs.com/en/components/navigation-drawers/) dropdown, to select one of four different views (which views are available [depend on the device breakpoints](https://vuetifyjs.com/en/customization/breakpoints/)):
* [Grid view](https://vuetifyjs.com/en/components/grids/)
* List view
* [Mondrian view](https://codepen.io/jh3y/pen/LYppyXM) (or, alternatively, [Muuri](https://haltu.github.io/muuri/))
* (optional) [Pinterest view](https://medium.com/swlh/creating-a-pinterest-style-image-gallery-in-vue-927836b7d173)

### Photo Detail Page

If a visitor selects a photo, they are taken to the photo detail page. On the photo detail page, they are shown a larger photo and, if the photo has received any comments previously, they are displayed underneath the photo but also have the opportunity to comment on the photo by selecting a comment button.

If a visitor selects the comment button and is not already logged in, clicking the **Add a Comment** button calls the Auth0 service (see below) and enables the visitor to log in or create an account using their social accounts (Google, Facebook, Twitter) or email.

## Commenting via Discourse

Once the user is authenticated (see below), they can comment on a post. The commenting back end is a [Discourse instance hosted on Digital Ocean](https://marketplace.digitalocean.com/apps/discourse) accessible at [chat.rememberinglouise.com](https://chat.rememberingl). All comments are grouped by photo; the `topic_id` [of the Discourse post](https://docs.discourse.org/#tag/Posts/paths/~1posts.json/post) maps to the `pubic_id` [of the Cloudinary image](https://cloudinary.com/documentation/search_api). All posts are to the [**_Photos_** category](https://chat.rememberinglouise.com/c/photos/5).

(It is unexpected that the visitor themselves, once logged in, goes to the [Discourse front end](https://chat.rememberinglouise.com) unless responding to an email. However, should they, the Auth0 login module would need to be similarly deployed.)

### Slideshow Mode

(vue-flux discussion here)

## Authentication and Roles

There are three actors/roles for this app (in addition to admin):

* Anonymous
* Authenticated for comments (Discourse app)
* Authenticated for updating/creating tags (Cloudinary service)

All authentication is manged by the Auth0 service


## API Server


## Static pages

* Home page
* About pate
* Service page
* How-to and FAQ pages

## Other elements

* NavBar
* footer
