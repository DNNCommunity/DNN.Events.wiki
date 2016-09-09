### Timezone Settings  

![Timezone Settings](Timezone Settings.png)  

Version|Setting|Description  
-------|-------|-----------  
3.3.8|Event Time Zone|Sets the timezone of the calendar instance. (**Prior to Events 6**: All events within the calendar instance are displayed as-is with no correction for system or user timezone. Events displayed from sub-calendars are corrected by the difference in timezone between the two. iCal exports and notifications are created based on the timezone. Note that the module does not accurately support DST since there is currently not DST support within DNN. The module attempts to correct for DST but may not be 100% accurate in all situations.)
3.3.8|Display Time Zone|If enabled the timezone is displayed in the edit view. Other displays of the timezone are controlled via the templates
6.0.0|Primary Display Time zone|Selects the preferred timezone that events will be displayed in. User is the timezone of the logged in user. Module is the timezone of the module. Portal is the timezone of the portal
6.0.0|Secondary Display Time Zone|Selects the backup timezone that events will be displayed in
6.0.0|Per Event Time Zones|Enables timezones to be configured on a per event basis. Default timezone is the module timezone. Detail view will display in the event timezone

[[Go back to: The Events Module Settings|Events Module Settings]]  