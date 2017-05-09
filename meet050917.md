# Meeting 4/25/17:
Return to: [[Committers-Weekly-Meeting]]

## AGENDA:
* First Joint Meeting
* EMS2/MMS3 open action items
  * Documentation upload
* Community Issues
  * Merge in 2.x
  * CSS Customization for PrinceXML
* Status
  * MMS
  * VE
  * MDK
* Programmatic
  * JIRA/Github Workflow
  * Wiki’s
    * 1 vs. 3
    * home for common tasks

## MEETING NOTES:
* First Joint Meeting
  * Move to 1pm Pacific
* Open Action Items
  * Documentation/Models
    * MDK: 
      * Open-source available, there is a branch in MDK that has a model that was extracted. A rough model has been uploaded for 2.x not yet moved to master branch. Hoping to do that before 3.0.0. 
      * https://github.com/Open-MBEE/mdk/blob/mdk-manual/src/main/dist/manual/MDKManual.mdzip
    * VE: 
      * Marie uploaded to /Documents in EMS-Webapp (PDF only no model).
      * It is a View Editor document internally (could be moved to a model).

* Community Issues
  * Merge in 2.x
    * There is a breaking change in VE 2.X that makes the diff and merge capability not work. It is not a well used feature in JPL so it was removed in a trade for performance reasons. It will be put back into Donbot.
  * Implement Swagger
    * Alfresco has a new Swagger implementation to auto Generate the Swagger documentation
    * We could hand create the Swagger using .YAML to replace the RAML
  * CSS for Prince.xml
    * The *.css is in the Util service
    * Documentation will be added to the release
* Status
  * MMS
    * RC2 branch is up
    * After this week will be moved to master and tag
    * Searching across Mounts (Project Usage) is implemented
    * Bulk GET is being implemented
    * Development is now on GitHub.com
    * Operational updates planned (pool updates)
    * Slack channel w/ Push Notifications, etc
      * How do we communicate yo?
  * VE
    * RC2 branch is up works with RC2 of MMS
    * Still doing internal development
  * MDK
    * RC4 is the latest
    * Source is entirely on Github, Bintray notifies you
    * MDK is published to jcenter
* Issues
  * move wiki to github.io site 
