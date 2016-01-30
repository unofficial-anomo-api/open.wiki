Ok I'm adding some api endpoints in a really sloppy notation that i worked off in an email when i first started working on this. most of the queries are post requests. some are gets. you can figure it out probably. ifyou cant search the repositories for how i implemented it. 

*note: version number is based on the build. v208 is the oldest to currently still function.

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/activity/close_announcement/<Token>/<Announcement ID>
**Method**: GET
**Description**:This acknowledges the Announcements they used to display at the top of the feed.
**Response** Code=Ok

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/activity/comment/<Token>/<ActivityID>
**Method**: POST
**Description**: This is the Comment end point that allows you to comment.
**Variables**: *** *Name="Content" -> Value="test"
Avatar, BirthDate, CheckinStatus, Content, CreatedDate, FacebookID, ID, NeighbourhoodID, NeighbourhoodName, PlaceID, PlaceName, UserID, Username

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/activity/detail/BYD2K3KM4PFB4CEU2HXY/1266/27
Activity Details - Picture
ActivityType, ActivityID, Avatar, BirthDate, CheckinPlaceID, CheckinPlaceName, CheckinStatus, Comment, CreatedDate, FacebookID, FromUserID, FromUserName, Gender, GiftFReceiverID, GiftReceiverName, Image, IsComment, IsFavorite, IsInvalid, IsLike, IsReported, IsStopReceiveNotify, LastUpdate, Lat, Like, List, Location, Lon, Message, NeibourhoodID, NeighbourhoodName, OriginalDate, OwnerAvatar, OwnerID, OwnerName, PlaceAddress, PlaceIcon, PlaceID, PlaceName, RefID, Share, Type

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/activity/detail/BYD2K3KM4PFB4CEU2HXY/2386/1
Activity Details - Status
ActivityType, ActivityID, Avatar, BirthDate, CheckinPlaceID, CheckinPlaceName, CheckinStatus, Comment, CreatedDate, FacebookID, FromUserID, FromUserName, Gender, GiftFReceiverID, GiftReceiverName, Image, IsComment, IsFavorite, IsInvalid, IsLike, IsReported, IsStopReceiveNotify, LastUpdate, Lat, Like, List, Location, Lon, Message, NeibourhoodID, NeighbourhoodName, OriginalDate, OwnerAvatar, OwnerID, OwnerName, PlaceAddress, PlaceIcon, PlaceID, PlaceName, RefID, Share, Type

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/activity/get_activities/7YEVOARGMEKWND5B4F3W/1/0/-1/0/0/0/0/0
Get User Activities

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/activity/like/BYD2K3KM4PFB4CEU2HXY/1266/27
Like
Code, ContentID, LatestLikeUserID, LatestLikeUserName, NumberOfLike

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/anomotion/random_anomo/BYD2K3KM4PFB4CEU2HXY
Random Game

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/anomotion/request_single_game/BYD2K3KM4PFB4CEU2HXY/1500/-1
Single User Game
AnomotionID, Avatar, BirthDate, Code, CoverPicture, Credits, FacebookID, NeighbourhoodID, NeighbourhoodName, TargetUserID, TargetUserName

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/flag/add/XE9STLY6UTRWEENWLYO1/1500
Flag Post

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/push_notification/get_notification_history/7YEVOARGMEKWND5B4F3W/1/1
Notification Numbers

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/block_user/YW5AFCQOTRYSGK3BOBZN/34240
Block User

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/check_app_version/2.0/android
Check Version

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/check_username_or_email_is_existed
Check If Email Exists
Username="username"
Email="email@email.com"

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/follow/YW5AFCQOTRYSGK3BOBZN/1500
Follow User

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/get_blocked_users/YW5AFCQOTRYSGK3BOBZN/34285
Get Blocked User List

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/get_list_follower//BYD2K3KM4PFB4CEU2HXY/14/1
Get Followers List

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/get_list_following//BYD2K3KM4PFB4CEU2HXY/14/1
GEt Following List

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/get_user_info/BYD2K3KM4PFB4CEU2HXY/14
Get User Info
AboutMe, Avatar, BirthDate, CoverPhoto, Credits, Email, FacebookID, FbEmail, FullPhoto, Gender, IsFavorite, IsReported, ListIntent, NeighborhoodID, NeighborhoodName, NumberOfFollowers, NumberOfFollowing, ProfileStatus, Tags, UserID, UserName

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/get_user_post/BYD2K3KM4PFB4CEU2HXY/14/1
Get User Posts
ActivityType, ActivityID, Avatar, BirthDate, CheckinPlaceID, CheckinPlaceName, CheckinStatus, Comment, CreatedDate, FacebookID, FromUserID, FromUserName, Gender, GiftReceiverID, GiftReceiverName, Image, IsBlock, IsBlockTarget, IsComment, IsValid, IsLike, IsReported, IsStopReceiveNotify, LastUpdate, Lat, Like, Lon, Message, NeighborhoodID, NeighborhoodName, OriginalDate, OwnerID, OwnerName, PlaceAddress, PlaceIcon, PlaceID, PlaceName, RefID, Type

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/list_avatar/1
List Male Avatars

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/list_avatar/2
List Female Avatars

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/list_intent
List Intent

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/list_interests
List Interests

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/login/
User Login
Username="username", Password="md5_password"
About, AllowAnomotionNotice, AllowChatNotice, AllowFollowNotice, AllowLikeActivityNotice, AllowRevealNotice, AllowSendGiftNotice, Avatar, BirthDate, Code, CoverPicture, Credits, Email, FacebookID, FbEmail, FullPhoto, Gender, ListIntent, ProfileStatus, Tags, Token, UserID, UserName

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/login_with_fb/
Login With FB
FacebookID="FbID", FbAccessToken="CA_Token", Email="email@email.com"
About, AllowAnomotionNotice, AllowChatNotice, AllowFollowNotice, AllowLikeActivityNotice, AllowRevealNotice, AllowSendGiftNotice, Avatar, BirthDate, Code, CoverPicture, Credits, Email, FacebookID, FbEmail, FullPhoto, Gender, ListIntent, ProfileStatus, Tags, Token, UserID, UserName

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/logout/7YEVOARGMEKWND5B4F3W/34285
Logout User

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/register
Register User
Email="email@email.com", Password="md5_password", UserName="user_name", BirthDate="1986-01-07", Gender="1", Tags="stuff", IntentIDs="1,5", Photo="crop_cau_male_5.png"
Avatar, BirthDate, code, Credits, Email, FacebookID, FbEmail, FullPhoto, Gender, IntentIDs, Photo, Token, UserID, UserName
Registering with Username requires Username value, Registering with FB requires FacebookID

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/register_device/YW5AFCQOTRYSGK3BOBZN
Device Registration
DeviceID="ID", Platform="android"

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/search_user/BYD2K3KM4PFB4CEU2HXY/34283/53.4630275/-113.4410933/1/0/0/0
Search User
Keyword="", IsSearchTag="0", City="Edmonton", State="AB", Country="Canada"
Avatar, BirthDate, Distance, Email, FacebookID, Gender, IsBlock, IsBlockTarget, IsFavorite, IsOnline, Lat, Lon, NeighborhoodID, NeighborhoodName, PlaceID, PlaceName, ProfileStatus, Status, Tags, UserID, UserName

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/update/BYD2K3KM4PFB4CEU2HXY
Update Profile
BirthDate="1981-01-07", Gender="1", Tags="Random,more,", Photo="**End Point URL**:http://anomo-sandbox.s3.amazonaws.com/Upload/crop_cau_male_5.png", CoverPhoto="**End Point URL**:http://anomo-sandbox.s3.amazonaws.com/Upload/conver_picture_bg.png", IntentIDs="1", Photo="crop_cau_male_5.png", AboutMe="something"
Avatar, BirthDate, Distance, Email, FacebookID, Gender, IsBlock, IsBlockTarget, IsFavorite, IsOnline, Lat, Lon, NeighborhoodID, NeighborhoodName, PlaceID, PlaceName, ProfileStatus, Status, Tags, UserID, UserName

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/update_privacy/BYD2K3KM4PFB4CEU2HXY/34283
Update Privacy Settings
AllowSendGiftNotice="0", AllowRevealNotice="0", AllowChatNotice="0", AllowAnomotionNotice="0", AllowCommentActivityNotice="0", AllowLikeActivityNotice="0", AllowFollowNotice="0"

**End Point URL**:http://ws.anomo.com/v208/index.php/webservice/user/update_user_location/7YEVOARGMEKWND5B4F3W/34285/53.4630336/-113.4410239
Update Location
Cit="Edmonton", State="AB", Country="Canada"