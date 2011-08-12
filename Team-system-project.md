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

I suppose the remapping of the URI can be done via the Team_Controller, and using routing. $this->uri->segment(2) and $this->uri->rsegment(2) will help. Not sure if the _remap() function can be used inside Team_Controller.






