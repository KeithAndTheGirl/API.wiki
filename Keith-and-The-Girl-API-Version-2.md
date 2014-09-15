# Overview
For all requests, use the following domain, path prefix and SSL. The requests should be sent using over HTTPS.
* https://www.keithandthegirl.com/api/v2/

The forward slash at the end of each endpoint URL is important.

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


## /feed/live/

Responds with whether the show is currently broadcasting a live event or not.

### Returns
* **broadcasting** `boolean` true if there is a live show broadcasting over the feed.

### Expect
* HTTP 200 (ok)

## /shows/details/

Gets the notes, pictures and forum thread URL of a specific show. Request a show based on the `showid`.

Some images have descriptions but not all of them do. To accommodate this, the title and description of an image can be combined to create the caption for the image. When both the title and description are available, you can display the caption like “title: description”. When only the title or description is available, just display that as it is.

### Request GET
* **showid** `integer` the unique id for the show
* **explicit** `integer` (optional) Whether or not to include explicit pictures in the results. 1=yes, 0=no. Default is not to include explicit pictures. Both request will return the explicit warning thumbnail but a request of 0 will return a picture that has a notice to visit the website to view it.

#### Example requests
* https://www.keithandthegirl.com/api/v2/shows/details/?showid=3026
* https://www.keithandthegirl.com/api/v2/shows/details/?showid=3026&explicit=1

### Returns
* **notes** `string` show notes meant to be displayed as bullet points with a bullet point for each new line.
* **forum_url** `string` url for the forum post
* **preview_url** `string` url for the preview media. Can be YouTube video or direct MP4/MP3 file.
* **images** `array` images from the show

#### images `array`
* **pictureid** `integer` the unique id for this image.
* **title** `string` title for the picture
* **description** `string` description that isn’t always used.
* **explicit** `boolean` whether or not this picture is explicit NSFW or NSFL
* **displayorder** `integer` The order to display these pictures in (starting from 1). The returned array will have pictures listed in the correct order so enumeration from 1-to-upper should work well.
* **media_url** `string` url for the full sized image

### Expect
* HTTP 200 (ok)
* HTTP 404 (not found) -- Not implemented yet.

## /shows/recent/
Get the 10 most recent shows typically used to show the free episodes that aren’t behind the VIP paywall.

The return is an overview of an episode with incomplete information on the show and the title. For complete show details, take the `showid` and lookup shows/details.

## Returns
An array of the following is returned for each show

* **ShowId** `integer` the unique id for a specific episode.
* **Number** `integer` the episode number of the series.
* **title** `string` episode title.
* **PreviewUrl** `string` when it’s there, it’ll be a YouTube video.
* **FileUrl** `string` the url of the media (mp3) to download.
* **Length** `integer` amount of time in seconds for the media (FileUrl)
* **FileSize** `integer` the media (FileUrl) file size in bytes.
* **Type** `integer` 0=audio 1=video
* **Public** `boolean` Whether or not this is available to the general * **public (non-vip). Since this is the recent, they’ll almost certainly all be true.
* **Timestamp** `unixtime` The date/time ET when the show was posted.
* **showNameId** `integer` link back to the show name
* **Guests** `array` An array of guests appearing on the show. This will always be included even if it’s empty.

#### Guests `array`
* **Data** `integer` Ignore.
* **ShowGuestId** `integer` The unique id for the guest.
* **RealName** `string` The name to display for the guest. This can be a nickname or a proper name so don’t try to parse it.
* **Description** `string` credits and general information about the guest.
* **PictureFilename** `string` ignore.
* **Url1** `string` A url credit for the guest. Can be their Facebook, Twitter,  personal website or something similar.
* **Url2** `string` Another url for the guest.
* **PictureUrl** `string` The url to a thumbnail sized picture of the guest with a maximum of 150px on either size. Note: this isn’t a square picture. It just has a maximum of 150 on any given side.
* **PictureUrlLarge** `string` The url to a large version of the guest picture with a maximum of 600px on any given side.

### Expect
* HTTP 200 (ok)

## /shows/series-overview/
Gets information on the different KATG series (KATG main shows plus VIP spin-offs).

EpisodeCount may be confusing. Some episodes are missing from the show listings causing the EpisodeCount not to match the episode number. For example, Keith and The Girl is up to episode *number* 1946 but, for various reasons, there are only 1940 episodes being returned by the API.

This is also the case for Super Hang but it will be cleared up when Hang Out with Me and Super Hang are combined.

To help clear up the confusion, I added EpisodeNumberMax so you'll know the latest episode number as well as how many episodes there are with EpisodeCount.

Names can be confusing here because years ago I created a bad naming convention with a table called `ShowName`. In your head, replace the name `ShowName` with “series” and you’ll understand the data. The `ShowName` table lists the details for a series, spin-off or bonus show. It was a mistake to call it `ShowName`. It should have been something like Series and `SeriesId`. Instead, we have to live with this goofy terminology.

### Returns
An array of details for each of the series

* **ShowNameId** `integer` the unique id for a ShowName (A.K.A. "series").
* **Name** `string` the name or title for a series.
* **Prefix** `string` An abbreviation which can be used when several shows are listed together..
* **VIP** `boolean` Whether or not this series is primarily VIP only.
* **SortOrder** `integer` A sort order used when displaying the series in a list.
* **Description** `string` The series description.
* **CoverImageUrl** `string` The url to use for the series. Around 600px large.
* **CoverImageUrl-Squared** `string` This is a version of the large cover image but guaranteed to be squared and proportional.
* **CoverImageUrl-200** `string` The cover image squared and scaled down to 200px.
* **CoverImageUrl-100** `string` The cover image squared and scaled down to 100px. Because of the small size, the image might be framed differently. Usually it's tighter on the hosts face.
* **ForumUrl** `string` The url to the root of the forum for this series.
* **PreviewUrl** `string` The url to a preview for the series. This is currently only used with KATGtv as a YouTube video.
* **EpisodeCount** `integer` The number of episodes in the series.
* **EpisodeNumberMax** `integer` The highest episode number in the series.

### Expect
* HTTP 200 (ok)

## /shows/list/
Returns a list of all shows for a series. Can be limited by showid and episode number.

VIP shows don’t list guests, show notes, and pictures in the typical way the main show does - yet. So, you won’t see any guest information or pictures - yet. This is normal. I’m working on fixing this for Danny so he could add show details for VIP episodes.

The recommended method of requesting a limited number of shows would be to use the “number” GET parameter. That’ll return results in the correct chronological order. Although ShowId would most likely return shows in chronological order, some shows newer shows have showid’s that are smaller than older shows.

The ShowId and Number parameters can be combined in the same request but it would be unusual to do so.

### Request GET
* **shownameid** `integer` the unique id for the series you’d like to lookup.
* **showid** `integer` (optional) Returns shows greater than and equal to the showid. NOT compatible with `limit`.
* **number** `integer` (optional) Returns shows greater than and equal to the episode number.
* **limit** `integer` (optional) Limits the results to the number requested. NOT compatible with `showid`.

A note about `limit`: It will return the requested records but, if an episode is missing from the sequence, it'll return the range expected. Given a sequence of 1,3,4,5, a request of `limit` 3 , starting from number 1, will return 1,3. I add `limit` to `number` and use the result as the max number in the SQL command. So, if episode 2 is missing, you'll still get records 1-3 but without 2. So, that'll be 2 records, instead of the expected 3 records.

#### Example request
* https://www.keithandthegirl.com/api/v2/shows/list/?shownameid=1 (warning: large results)
* https://www.keithandthegirl.com/api/v2/shows/list/?shownameid=1&number=1900
* https://www.keithandthegirl.com/api/v2/shows/list/?shownameid=1&showid=2984

### Returns
An unnamed array of information for each of the shows requested

* **ShowId** `integer` the unique id for a specific episode.
* **Number** `integer` the episode number of the series.
* **title** `string` episode title.
* **VideoFileUrl** `string` when it’s there, it’ll be an HLS video stream for VIP videos.
* **VideoThumbnailUrl** `string` when it’s there, it’ll be the thumbnail for the VideoFileUrl video.
* **PreviewUrl** `string` when it’s there, it’ll be a YouTube video.
* **FileUrl** `string` the url of the media (mp3) to download.
* **Length** `integer` amount of time in seconds for the media (FileUrl)
* **FileSize** `integer` the media (FileUrl) file size in bytes.
* **Type** `integer` 0=audio 1=video
* **Public** `boolean` Whether or not this is available to the general * **public** = not a VIP restricted show. For KATG main show, the 10 most recent shows should be the only ones that return as public. VIP only shows (like What's My Name) should return all as non-public or "0". Other shows, like Hang Out With Me, could return a mix of public and non-public episodes.
* **Timestamp** `unixtime` The date/time ET when the show was posted.
* **showNameId** `integer` link back to the show name
* **Guests** `array` An array of guests appearing on the show. This will always be included even if it’s empty.

#### Guests `array`
* **Data** `integer` Ignore.
* **ShowGuestId** `integer` The unique id for the guest.
* **RealName** `string` The name to display for the guest. This can be a nickname or a proper name so don’t try to parse it.
* **Description** `string` credits and general information about the guest.
* **PictureFilename** `string` ignore.
* **Url1** `string` A url credit for the guest. Can be their Facebook, Twitter,  personal website or something similar.
* **Url2** `string` Another url for the guest.
* **PictureUrl** `string` The url to a thumbnail sized picture of the guest with a maximum of 150px on either size. Note: this isn’t a square picture. It just has a maximum of 150 on any given side.
* **PictureUrlLarge** `string` The url to a large version of the guest picture with a maximum of 600px on any given side.

### Expect
* HTTP 200 (ok)


## /vip/authenticateuser

Used to authenticate a VIP member and get the data needed to set the login cookies so the requests for VIP restricted files can be authenticated properly. The application will need to send the following two cookies: **KatgVip_uid** and **KatgVip_key**

NOTE: This information **must** be POSTed over a secure connection. Use https://www.keithandthegirl.com

### Request POST
* **email** `string` The VIP email address associated with this member.
* **password** `string` The VIP password to authenticate the member with.

### Returns
* **error** `boolean` whether or not the login was successful.
* **message** `string` a message to display to the user. This should always be displayed if it's a non-empty string. This will show the reason for the error, if it's a failed login attempt. It also shows a success message, if it's a successful attempt. It'll useful for sending messages like "Your subscription will expire in X days." or other notice to VIPers when there's a successful login.
* **Email** `string` The email address of the logged in member. This will likely be the same as the email used to sign in.
* **KatgVip_uid** `integer` The VIP member user ID. This exact field name and value needs to be set as a cookie when requesting VIP files.
* **KatgVip_key** `string` The VIP member key. This exact field name and value needs to be set as a cookie when requesting VIP files.

### Expect
* HTTP 200 (ok)


## /cache/force-refresh

This is a fail-safe method of resetting the app in case there is bad data stuck in the cache due to invalid information in the API. The endpoint will return a date. If this date is newer than the one you have stored, or you don't have a date stored yet, store the new date and delete all the API cache and pull in all new information. 

pseudo code
````
my-force-refresh-date = saved-settings('cache-force-refesh');
new-force-refresh-date = make-http-request('cache-force-refesh-API-endpoint');

if (my-force-refresh-date is empty OR 
    my-force-refresh-date is older than than new-force-refresh-date) then

    delete-all-cache;
    save-setting('cache-force-refresh', my-force-refresh-date);

end if
````

### Request GET
no parameters required.

### Returns
* **date** `unixtime` The date when the last refresh request was made. If this is newer than the date you have stored, delete your cache.

### Expect
* HTTP 200 (ok)
