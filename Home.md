# MailChimp Subscriptions[&para;](#MailChimp-Subscriptions)

Using this module you can quickly see if a person is subscribed or not to your MailChimp newsletters (called Lists in MailChimp).  Additionally it has convenient one-click functionality to subscribe or unsubscribe the person to the list.

![](https://raw.githubusercontent.com/RefreshCache/arena-cccev-mailchimp/downloads/misc/Screenshot1.png)

The example above shows the module installed directly onto the Person Details "Individual Information" page-tab, however you can put it on any page that has a reference to the person ID or person GUID in the querystring.

_NOTE: It is important to note that the module does the checking dynamically (on the fly) directly from MailChimp so you will probably not want to give view access to this module to anyone who does not actually need it otherwise you may experience slower performance as MailChimp auto-throttles your api connection._

The module also maintains a record of who you have unsubscribed and/or attempted to subscribe against a local, Arena newsletter subscribers list.  I say "attempted" because the person must still choose to opt-in once they receive the opt-in notice from MailChimp, and even though you've attempted to subscribe them (and your local Arena newsletter subscribers shows that they are subscribed) they are not actually subscribed until they opt-in.  For this reason, it is somewhat difficult to actively and accurately sync the Arena newsletter subscribers list with the MailChimp subscribers list.

## Installation[&para;](#Installation)

To install the module go fetch it from the downloads area.  Once the installation completes you can edit the Arena Lookups to setup each List you wish to display as described in the Lookup section below.

Note: The module also depends on the two DLLs: MailChimp_v1_1.dll and CookComputing.XmlRpcV2.dll

### Lookup: Cccev MailChimp Lists[&para;](#Lookup-Cccev-MailChimp-Lists)

To link one of your MailChimp lists to the module, you simply add it to the "Cccev MailChimp Lists" Lookup.  The module will display subscription information for each active item in this lookup.

### Value[&para;](#Value)

This is the name of your List/Newsletter.  It does not have to match the names used in MailChimp or Arena but it probably makes good sense to do so.

### ListID[&para;](#ListID)

This is the unique string ID of the MailChimp list.  You will find this ID specified at the bottom of the page under the "settings" or "list settings" for your MailChimp list.

### NewsletterID[&para;](#NewsletterID)

This is the Arena ID (int) of a corresponding Arena Newsletter where subscribes and unsubscribes will be locally recorded.

### Last Sync[&para;](#Last-Sync)

This setting is not used at this time.

### ImageURL[&para;](#ImageURL)

This is the background image used when displaying status for the Newsletter/List.  The image will be used along with the corresponding "buttonSubscribe" and "buttonUnsubscribe" CSS classes which will be overlayed on top of the image as specified in the mailchimpsubscription.css stylesheet. An example image along with the images used in the two CSS classes are shown here to illustrate:

![](https://raw.githubusercontent.com/RefreshCache/arena-cccev-mailchimp/downloads/misc/Example_Image.png) ![](https://raw.githubusercontent.com/RefreshCache/arena-cccev-mailchimp/downloads/misc/Subscribed_List.png) ![](https://raw.githubusercontent.com/RefreshCache/arena-cccev-mailchimp/downloads/misc/Not_Subscribed_List.png)

If you do not specify an imageURL a default one will be used and the name (ie. Lookup "value") will be overlayed as shown in the example screenshot at the top of this page.