##
##  ________________   ____ __________________ ___.____    .____    .___ 
##  \__    ___/  _  \ |    |   \__    ___/    |   \    |   |    |   |   |
##    |    | /  /_\  \|    |   / |    |  |    |   /    |   |    |   |   |
##    |    |/    |    \    |  /  |    |  |    |  /|    |___|    |___|   |
##    |____|\____|__  /______/   |____|  |______/ |_______ \_______ \___|
#                   \/                                    \/       \/  
##   __________  _________ _________                     .__        __   
##   \______   \/   _____//   _____/   ______ ___________|__|______/  |_ 
##    |       _/\_____  \ \_____  \   /  ___// ___\_  __ \  \____ \   __\
##    |    |   \/        \/        \  \___ \\  \___|  | \/  |  |_> >  |  
##    |____|_  /_______  /_______  / /____  >\___  >__|  |__|   __/|__|  
##           \/        \/        \/       \/     \/         |__|     
##    _________________________________________________________________
##                                        | For Recently Added Content |
##
##                                                              [ v1.0 ]
##
##	Created by: Josh McIntyre |  joshlee[at]hotmail.ca
##	Facebook: https://www.facebook.com/joshua.lee.mcintyre
##	Twitter: https://twitter.com/excidius
##                             
##	____________
##	INSTALLATION
##	‾‾‾‾‾‾‾‾‾‾‾‾
##	You'll need a WEB Server to store and access the RSS/XML file. I recommend Apache2.
##
##	Under Tautulli > Settings > Notification Agents
##	Add a new notification agent > Script
##	Choose the script folder, script file. (This File Location)
##	Set Script Timeout to 0
##	Write a description if you wish.
##	Click the 'Triggers' tab, choose 'Recently Added'
##	Click the 'Arguments' tab, choose 'Recently Added' and add this line:
##	{filename} {media_type!c}<movie> {title} {year} {rating} </movie><episode> {show_name} {season_num00} {episode_num00} </episode>{poster_url} {imdb_url} {summary} {genres} {actors} {directors} {plex_url} {tagline}
##
##	If you want Images in your RSS
##	You need an Imgur.com account and also to register for a new application.
##	Register a new application here: https://api.imgur.com/oauth2/addclient
##	Enter an Application Name, Email, and Description, and select the option "OAuth 2 authorization without a callback URL".
##	You will receive a new client_id for your application. Enter this value for the "Imgur Client ID" in the Tautulli Settings > Notification and Newsletters
##	_______________
##	TROUBLESHOOTING
##	‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾
##	Nothing will show up right away, it'll only add items to your RSS as Tautulli discovers new content added to your PLEX server.
##	Only Movies and Episodes will be put into the feed. Deleted items in your PLEX library will remain in the feed.
##	If by some chance your RSS/XML gets corrupt.. Just delete the XML file and let the script create a new one.
##	I've only tested this script in an Ubuntu Server enviroment. It should be compatible with most linux distros.


## XML_File: RSS File Location..
	XML_File="/var/www/html/rss/rss.xml"
## TMPFOLDER: Folder location for temp file needed for the script.
	TMPFOLDER="/tmp" 
## RSSTITLE: Title of RSS Feed.
	RSSTITLE="My Plex Server"
## RSSLINK: URL for RSS Feed.
	RSSLINK="https://app.plex.tv/desktop"
## RSSDESCRIPTION: Descrption of RSS Feed.
	RSSDESCRIPTION="Recently added content.."
## RSSAMOUNT: The amount of items in the feed.
	RSSAMOUNT="20"
## LINK_IMDB_OR_PLEX: Choose Item Link. 1 for IMDB URL. 2 for a PLEX URL of the item on your server.
	LINK_IMDB_OR_PLEX="1"
## SUMMARY_OR_TAGLINE: Choose Item Description. 1 for Summary or 2 for a short Tagline.
	SUMMARY_OR_TAGLINE="1"