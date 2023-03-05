### If you use an adblocker

Some adblockers block requests to localhost, which prevents the extension to connect to adapters.  
To fix this, add the following to your adblock's filter list: 

```
@@||localhost^8974
@@||localhost^8698
```

These are the ports for built-in adapters. If you add a custom adapter, you will have to add a new line with the port you chose.

Here's where to find your filter list:
 - Brave - brave://settings/shields/filters
 - Ublock Origin
     - Open the extension settings (different on each browser)
     - Go to the 'My Filters' tab
