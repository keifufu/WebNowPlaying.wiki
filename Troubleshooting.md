### Windows firewall is blocking x adapter
The first time you run any adapter, it will probably give you a firewall popup.  
If you deny it, you will have to allow the app manually.  
Search for "Allow an app through the Windows Firewall" and open the program.  
Press "Change settings" on the top right of the window and search for the program you want to allow, you'll want to allow both private and public networks.  
Example: For Rainmeter it would look like this:  
![rainmeter firewall](https://oldimg.noonly.net/ZU4Y6DYkqx.jpg)

### If you use an adblocker

Some adblockers block requests to localhost, which prevents the extension to connect to adapters.  
To fix this, add the following to your adblock's filter list: 

```
@@||localhost
```

Here's where to find your filter list:
 - Brave - brave://settings/shields/filters
 - Ublock Origin
     - Open the extension settings (different on each browser)
     - Go to the 'My Filters' tab
