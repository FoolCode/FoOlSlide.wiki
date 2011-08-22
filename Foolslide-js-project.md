foolslide.js is composed of two parts:

* $.foolslide() that deals with retrieving arrays from the API and storing to avoid unnecessary calls
* $(element).foolslideui() that deals with graphic stuff in jQuery way

When creating a foolslideui object, one creates a foolslide object. You can always use both created objects as $.foolslide.function() and $.foolslideui.function(), as long as they are the first created. I suggest not creating more than one.

$.foolslide and $.foolslideui are simply jQuery.variablename.

### Status and how to use $.foolslide

$.foolslide has available almost all API methods for the reader, beside the readerTeam() that would get all the chapters by a team, and readerJoint(), that would get all the chapters by a joint. They're going to be there soon, as soon as I figure out how to avoid duplicating code.

All functions return {comics: [], chapters: [], pages: [], teams: []}

* $.foolslide.readerComics({direction: "asc", orderby: "name", per_page: 40, page: 1});
 * returns just the comics in ordered array
* $.foolslide.readerComic({id: 0, stub: "", uniqid: "", orderby: "chapter", direction: "asc", slideUrl: plugin.settings.slideUrls[0], forceChapters: false, forceCache: false});
 * forceChapters must be set to true to fetch also the chapters. The direction and orderby is for the chapters. the url defaults to the first in the slideUrls array.