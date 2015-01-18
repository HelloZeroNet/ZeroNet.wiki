Example code in [[ZeroNet Developer Documentation]]

# Standard commands

##### siteInfo
 - Return: <dict> All information about the site

##### serverInfo
 - Return: <dict> All information about the server

##### channelJoin channel
 - Request notifications about sites's events.
 - Return: None
 - Parameters:
   * channel: Channel to join
     - siteChanged (joined by default): peers_added, file_started, file_done, file_failed

##### actionSiteUpdate address
 - Force check and download changed content from other peers
 - Return: None
 - Parameters:
   - address: Address of site want to update (only current allowed without ADMIN permission)

##### wrapperNotification type message [timeout]
 - Display a notification
 - Return: None
 - Parameters:
   - type: info, error, done
   - message: The message you want to display
   - timeout (optional): Hide display after this interval (milliseconds)

# Admin commands
(requires ADMIN permission in data/sites.json)

##### siteList
 - Return: <list> SiteInfo list of all downloaded sites

##### channelJoinAllsite channel
 - Request notifications about every site's events.
 - Return: None
 - Parameters:
   * channel: Channel to join (see channelJoin)

##### actionSitePause address
 - Pause site serving
 - Return: None
 - Parameters:
   - address: Address of site want to pause

##### actionSiteResume address
 - Pause site serving
 - Return: None
 - Parameters:
   - address: Address of site want to pause