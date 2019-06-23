### Frontend Routes

Our components are organized as follows:

* `Root`
  * `App`

The following routes, defined in App, will render components.

* exact path `/`
  * `Splash`
    * `SplashHeader`
    * `SplashMain`
    * `SplashFooter`
* path `/login`
  * `SessionForm`
* path `/register`
  * `SessionForm`
* path `/channels`
  * `ServerNav`
  * `UserBar`
* path `/channels/@me`
  * `DMNav`
* path `/channels/@me/:dmId`
  * `DMHeader`
  * `MessageBox`
* path `/channels/:serverId`
  * `ServerBar`
* path `/channels/:serverId/:channelId`
  * `ChannelHeader`
  * `MessageBox`
  * `MemberBar`