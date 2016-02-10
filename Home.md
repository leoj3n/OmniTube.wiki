Welcome to the OmniTube wiki! This page will temporarily hold notes about upgrading from v2 to v3 API.

https://pypi.python.org/pypi/selenium
https://developers.google.com/youtube/v3/guides/implementation/channels

For example:

https://gdata.youtube.com/feeds/api/users/default?access_token=xxx&v=2&alt=json
...becomes...
https://www.googleapis.com/youtube/v3/channels?part=snippet%2CcontentDetails%2CbrandingSettings%2CinvideoPromotion&mine=true&access_token=xxx