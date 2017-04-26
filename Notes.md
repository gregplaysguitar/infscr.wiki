Infinite scroll V2
==================

Requirements
------------

- Drop in solution ala original
- back button fix as painless as possible
- no dependencies (jquery free, but works optionally as a jquery plugin)
- Can't rely on custom backend implementations for back button fix

API
---

    var infscr = new window.Infscr({
      container: htmlelement,
      contentSelector: string,
      nextSelector: string,
  
      // other options - content loaded events/callbacks
      // needs hooks for layout libraries
    });


Back button ideas
-----------------

1. Save page results in cache

   - requires ajax page loading and integration with whatever ajax system
     is in use

2. Save cached content in sessionStorage

   - would need to avoid any prompts to the user to enable this
   - <http://dev-test.nemikor.com/web-storage/support-test/> - 5mb should be plenty?
   - store up to a certain mb then stop? can we query sessionStorage size?

3. Remember container height and page number; load pages sequentially into
   container.

   - could be crazy/silly with lots of pages
   - but, probably works in all cases with no customisation
   - Use <https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage> 
     with cookie fallback

4. Remember container height and page number, and somehow remember element
   positioning, so just load in current page. Load in previous pages if the
   user scrolls up.

   - Probably can't work with layout libraries

5. Remember page number; just load that page at top of screen. Offer some
   sort of mechanism to view previous.

   - might seem a bit shonky to the user

Ideas
-----

- canOverwrite method to check whether the current page can be overwritten
  by cached content?

- Need a "sanity check" value which can be compared to see if the cached
  content matches. Default could be length of html, or don't use by default.
  For cag it's the href of the next link as this contains the order_token

- use #fragment to remember which page we're at, might solve above problems


Links
-----

https://ponyfoo.com/articles/testing-javascript-modules-with-tape  
https://www.smashingmagazine.com/2016/03/pagination-infinite-scrolling-load-more-buttons/  
http://sinonjs.org  
https://medium.com/javascript-scene/why-i-use-tape-instead-of-mocha-so-should-you-6aa105d8eaf4#.w4fu7ole2  
https://github.com/ericelliott/essential-javascript-links/blob/master/README.md 