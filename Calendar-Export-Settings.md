### Calendar Export Settings ![iCal](iCal.png)  

![Calendar Export Settings](Calendar Export Settings.png)  

Version|Setting|Description  
-------|-------|-----------  
5.1.4|Owner Email Address Export|Includes the owner email address in the event export (.ics). If disabled a false email address is generated.
5.0.1|Owner Email for Unregistered User|Includes the owner email address in the event export (.ics) for unauthenticated users. If disabled a false email address is generated.
5.2.0|Show iCal icon on icon bar|Shows the iCal icon on the icon bar. Clicking this icon will generate a .ics file for all events in the module, subject to the filters below.
5.2.0|Enable Event .ics Emailing|Enables the emailing of a .ics file to a specified email address on the detail view. This is displayed near the reminder options, and is separate to the iCal export options shown at the bottom of the detail view.
6.0.0|Show URL in Location|When enabled the location url is included in the location field in the iCal export.
6.0.1|Include Calname in .ics|When enabled the attribute X-WR-Calname is included in the export which is used by Calendar applications to name the imported calendar.
5.2.0|Days Before|Sets the number of days before the current day to include in the iCal export.
5.2.0|Days After|Sets the number of days after the current day to include in the iCal export.
5.2.0|URL to append|Each event in the .ics file has a url element. Entering something in URL to append, adds it to the end of the url for the event. This can be used for supporting Google Analytics source and medium tags for instance.
5.2.0|Enable Default Image|By default the url to the event image (if any) is added in the Attach element in the .ics file. You can specify using this option what the default image is that should be output for events without an image. This is useful for facebook synchronisation where an image on an event makes it more visible.
5.2.0|iCal URL|In situations where you do not wish to display the iCal icon on the icon bar and cannot therefore easily identify the correct url to the module iCal feed, this shows the url. This url can be entered into the calendar synchronisation mechanisms of other calendars such as Google Calendar, Microsoft Outlook and Facebook (e.g. iCalendar to Event).  

[[Go back to: The Events Module Settings|Events Module Settings]]  