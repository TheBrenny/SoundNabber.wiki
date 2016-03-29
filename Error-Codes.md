# Error Codes
This page contains all the error codes that can be found within SoundNabber.

Table Of Contents:
- [1000](#1000)

## 1000
**Error 1000 is created by having an unknown, or invalid `ClientID` for SoundCloud.**

### 1000 Causes
1. When first running SoundNabber, you will be asked to fill out the missing items from `sn_config.json`. When reaching the "SoundCloud Developer ID" question, if you enter an invalid ID as per `validateClientId(cid)` you will reach this error. (Unknown ClientID)
2. If SoundNabber receives a "HTTP 403 Access Forbidden" error on any links, this error will be thrown. (Invalid ClientID)

### 1000 Fixes
This issue can be fixed by:

1. Removing the clientId line from the `sn_config.json` file and restarting SoundNabber, or
2. Creating an Application on [SoundCloud Developers](http://soundcloud.com/you/apps/new).