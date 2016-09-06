# Frequently Asked Questions  

[Date Format](https://github.com/DNNCommunity/DNN.Events/wiki/Frequently-Asked-Questions#date-format)

## Date Format  
One of the most commonly asked questions on this forum is __how to get the date format to be something other than mm/dd/yy.__  
 
It should be noted that this is not controlled by the Events Module. The module formats dates using standard date strings which present date according the Culture or Language specified in the user or portal settings. Therefore the module can be presented to users in multiple languages with dates being presented as appropriate for all users.

Language detection works differently for users who are logged in or not:
* **Not logged in** - DNN will by default check the browser language, which is often set to en-US by default. Enable Browser Language Detection can be found in the Language Settings dialogue in Admin/Languages in DNN 5.x. Other than that it will use the portal default settings set in Admin/Languages.
* **Logged in** - it uses the languages set in the users profile - User Settings/Manage Profile  

The way to set this up correctly is to:  

    1. Install Language  

Install the languages you require via the Languages dialogue (DNN 4.x in the Host menu, DNN 5.x/6.x in the Admin menu) or ask your service provider to add any that you need. For UK English you will need to install English (UK) - en-GB. In this dialogue I typically disable browser language detection, because often browsers are configured to en-US as default.  

    2. Configure your Site  
  
  
In DNN 4/5 in the Site Settings dialogue in the Admin menu, under Advanced Settings, then Other Settings, configure the default language
In DNN 6 in the Admin/Language dialogue set the Site Default
Configure your Users
For each user (and this is best done when you first set up the site, because they pick up the default you just specified in the Site Settings), change the Preferred Locale in the Manage Profile section of their user profile.
Dates should now display in the correct format. For the UK (and I'm sure for other counries as well), it will also show weeks starting on a Monday rather than a Sunday which is the norm in the US.