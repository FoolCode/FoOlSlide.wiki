## Team System
FoOlSlide is structured as 

* account (extending Account_Controller.php)
* reader (extending Public_Controller.php)
* admin (extending Admin_Controller.php)

These controllers extend MY_Controller.php.

To be added is /team, that should extend Team_Controller.php, that extends MY_Controller.php  
Because it's team based, and every user can be in multiple teams, we must use the remap within controller function to achieve this kind of URL, if in example we were accessing the priorities list:
/team/foolrulez/priorities/list

The folders would be like:

* /application/controller/team/priorities.php (a list of releases ordered by status)
* /application/controller/team/release.php (overview on single release)
* /application/controller/team/translation.php (system to translate inside of foolslide, better documented later)
* /application/controller/team/attachments.php (system to attach RAWs and eventual files to each release, private and public)
* /application/controller/team/reader.php (manga reader with deactivable translation on the image and even threaded comments on it)

I suppose the remapping of the URI can be done via the Team_Controller, and using routing. $this->uri->segment(2) and $this->uri->rsegment(2) will help. Not sure if the _remap() function can be used inside Team_Controller.

## releases.php Datamapper model

To create a way to track the releases for the team, we create a new releases Datamapper object. This is a peculiar object, because we use it more as a linking table than for anything else. We'll have to link objects to this.  
The logic is that by searching a release, we get all the linked components. More detail follow.

#### Chapter datamapper Object
We will need more than a chapter_id for this, because we might need more collections of images around this. At FoOlRulez we call them "proofing reader". Therefore we'll add a "release_id" to the Chapter Datamapper object. This way we can search Chapter() by release_id and find all the versions of the edited chapter for this release. Through chapter we can also fetch all the data of the comic.  
Chapters will be hidden before release state has been set to public.

#### Translations Datamapper Object (to be created)
We will have many bits of the same translation. Because we need each bubble separated and with coordinates, this will be basically a huge database of _translation of single lines_, rather than pages or whole chapters.  
To keep the translation in order, we will link it to the release, and add a page_number field, to identify the page the translations belong to, without having to worry about having multiple chapters.  
This would need an easy way to change page numbers in case pages are added in the middle, or removed.  
Always create a new entry on save, and always grab the latest created. This way we achieve wiki versioning, but on single lines.  **because of this, the autoincremented ID can't be used, and we must use another ID, like trans_id, to identify the bubble, and rather use autoincremented ID to define the version.**  
An import/export system would be very needed for this. Wiki export would work best, since it's predictable enough so it can be imported back.

#### Comment Datamapper Object (to be created)
We need to give support for threaded comments for the translations. It's not an issue to make threaded comments, as it's just trans_id and in case reply_to.  
The issue is that translations have versions. We have to save in each comment both the trans_id the autoincremented ID, so we can see it the comment at any version, as well as having a popup to see to which version of the translation it was referring to.  
A fun idea is making the older comments go above the translation when it's changed, so it's easier to see when the translation was last changed. Under the translation goes what wasn't taken care of.  

I have in mind the FoOlRulez method here, where the translator has to fix his own translation upon comments. There should be a √ icon beside the comments so they can be accepted, and the translation go lower. This is JavaScript stuff.

#### Attachments Datamapper Object (to be created)
A very generic file entry. Let's say the group wants to add an HTML file along with the release with translation notes, this file will be included and downloadable anytime from the reader as single file or inside the ZIP.  
It can also be used to share RAWs in private, and other props needed for the scanlation, like PSDs.