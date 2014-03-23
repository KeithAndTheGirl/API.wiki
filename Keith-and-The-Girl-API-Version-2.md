# Overview
To use SSL, use the www domain prefix. For all other requests, use app domain prefix.
SSL: https://www.keithandthegirl.com/api/v2/
Normal:  http://app.keithandthegirl.com/api/v2/

The forward slash at the end of each URL is important.

## /events/

A JSON conversion of the KATG calendar found here http://KATG.com/calendar However, this implementation is buggy and needs to be improved. Errors like recurring events that have a date change show up as double.

Any improvements will likely happen with this URL and the return values should remain the same. There shouldn’t be a need to change the code that uses this URL.

### Returns
* **events** `array` list of upcoming events

#### events `array`
* **eventid** `string` unique value for this event
* **title** `string` name of the event. It will contain the guest information if it starts with “Live Show with”
* **location** `string` physical location of an event. Hardly used.
* **startdate** `string` date and time ET ex: mm/dd/yyyy hh:mm
* **enddate** `string` date and time ET ex: mm/dd/yyyy hh:mm
* **details** `string` Usually the same information. It can be ignored within an app if it says “here’s how to listen…” because the app is how they’ll listen.

### Expect
* HTTP 200 (ok)

