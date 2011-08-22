foolslide.js is composed of two parts:

* $.foolslide() that deals with retrieving arrays from the API and storing to avoid unnecessary calls
* $(element).foolslideui() that deals with graphic stuff in jQuery way

When creating a foolslideui object, one creates a foolslide object. You can always use both created objects as $.foolslide.function() and $.foolslideui.function(), as long as they are the first created. I suggest not creating more than one.

$.foolslide and $.foolslideui are simply jQuery.variablename.

### Status and how to use $.foolslide

$.foolslide has available almost all API methods for the reader, beside the readerTeam() that would get all the chapters by a team, and readerJoint(), that would get all the chapters by a joint. They're going to be there soon, as soon as I figure out how to avoid duplicating code.

All functions return {comics: [], chapters: [], pages: []} where the objects in the arrays are exactly the ones you'd have in the PHP version of FoOlSlide.

* $.foolslide.__readerComics__({direction: "a**sc", orderby: "name", per_page: 40, page: 1});
 * returns just the comics in ordered array
* $.foolslide.__readerComic__({id: 0, stub: "", uniqid: "", orderby: "chapter", direction: "asc", slideUrl: plugin.settings.slideUrls[0], forceChapters: false, forceCache: false});
 * forceChapters must be set to true to fetch also the chapters. The direction and orderby is for the chapters. the url defaults to the first in the slideUrls array.
* $.foolslide.__readerChapters__({direction: "asc", orderby: "created", per_page: 40, page: 1});
 * basically used only to get the latest chapters. Most likely you'll be interested in inverting the direction.
* $.foolslide.__readerChapter__({id: 0, comic_id: "", volume: "", chapter: "", subchapter: "", team_id: "", joint_id: "", forcePages: false, forceCache: false, slideUrl: plugin.settings.slideUrls[0]});
 * forcePages must be set to true to fetch the pages. slideUrl is always set to the first inserted. Only by ID will work in FoOlSlides on version 0.7.6 and less.

__Use these as much as you want__, especially to get the single comic or the single chapter. It will call the server quite rarely.