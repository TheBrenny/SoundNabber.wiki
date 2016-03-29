# Error Code 1000
**Error 1000 is created by having an unknown, or invalid `ClientID` for SoundCloud.**

## Causes
1. When first running SoundNabber, you will be asked to fill out the missing items from `sn_config.json`. When reaching the "SoundCloud Developer ID" question, if you enter an invalid ID as per `validateClientId(cid)` you will reach this error. (Unknown ClientID)
2. If SoundNabber receives a "HTTP 403 Access Forbidden" error on any links, this error will be thrown. (Invalid ClientID)