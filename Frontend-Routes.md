### Frontend Routes Overview
The frontend components of Slant are organized as follow: 

* `Root`
  * `App`

The following routes, defined in `App`, describe components rendering on the page in more details. 
### When logged out
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
### When logged in
* `/client/:channelName`
  * `SearchBar` (top)
  * `NavBar` (main-left)
  * `ChatSpace` (main-center and main-right) The general channel is shown as default when user first logs in  
  * `InformationPanel` (hidden, when open: main-right)
  * `CreateConversation` (modal)
  * `UserProfile` (dropdown)
* `/client/channels`
  * `SearchBar` (top)
  * `NavBar` (main-left)
  * `ChannelBrowser` (main-center and main-right)
  * `CreateChannel` (modal)
