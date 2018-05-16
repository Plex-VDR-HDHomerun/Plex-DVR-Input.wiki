Welcome to the Plex-DVR-Input wiki!

These are just some of the Plex Identifier commands I've gathered for attempting to parse epg, recordings and channels from PMS into Live Channels:

GET 127.0.0.1:32400/transcode/sessions/?X-Plex-Token=xxxxxxxxxxxxxxxxxxx >> livetv.xml
GET 127.0.0.1:32400/livetv/sessions/?X-Plex-Token=xxxxxxxxxxxxxxxxxxxxx >> enc.xml
GET 127.0.0.1:32400/media/grabbers/devices/3/channels?X-Plex-Token=xxxxxxxxxxxxx >> channels.xml
GET 127.0.0.1:32400/livetv/dvrs/?X-Plex-Token=xxxxxxxxxxxxxxxxx >> dvrs.xml
GET 127.0.0.1:32400/tv.plex.providers.epg.onconnect:23/all?X-Plex-Token=xxxxxxxxxxxxxxxx >> all_epgdata.xml
GET 127.0.0.1:32400/tv.plex.providers.epg.onconnect:23/sections/2/all?X-Plex-Token=xxxxxxxxxxxxxxxxxxxx >> shows_on_now.xml
GET 127.0.0.1::32400/tv.plex.providers.epg.onconnect:23/sections/2/channel?X-Plex-Token=xxxxxxxxxxxxxxxxxxxx >> channels_w_logos.xml
GET 127.0.0.1:32400/tv.plex.providers.epg.onconnect:23/watchnow/all?X-Plex-Token=xxxxxxxxxxxxxxxxxx >> on_now_grid
GET 127.0.0.1:32400/media/subscriptions/?X-Plex-Token=xxxxxxxxxxxxxxxxxxxxxxxxx >> scheduled_recording.xml



