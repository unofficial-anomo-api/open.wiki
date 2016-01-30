Ok I'm adding some api endpoints in a really sloppy notation that i worked off in an email when i first started working on this. most of the queries are post requests. some are gets. you can figure it out probably. if you cant search the repositories for how i implemented it. 

*note: version number is based on the build. v208 is the oldest to currently still function. These were all from v2 and probably outdated but the last list I had. Some of implementations in the code are way more detailed than these details.

***

**End Point URL**: /activity/close_announcement/**Token**/**Announcement ID**

**Method**: GET

**Description**:This acknowledges the Announcements they used to display at the top of the feed.

**Response** Code=Ok

***

**End Point URL**: /activity/comment/**Token**/**ActivityID**

**Method**: POST

**Description**: This is the Comment end point that allows you to comment.

**Variables**:
****
 *Name="Content" -> Value="test"

**Response Values** Avatar, BirthDate, CheckinStatus, Content, CreatedDate, FacebookID, ID, NeighbourhoodID, NeighbourhoodName, PlaceID, PlaceName, UserID, Username

***

**End Point URL**: /activity/detail/**Token**/**RefID**/**ActivityType**

**Method** GET

**Description**Calls up the status details 

**Response Values** ActivityType, ActivityID, Avatar, BirthDate, CheckinPlaceID, CheckinPlaceName, CheckinStatus, Comment, CreatedDate, FacebookID, FromUserID, FromUserName, Gender, GiftFReceiverID, GiftReceiverName, Image, IsComment, IsFavorite, IsInvalid, IsLike, IsReported, IsStopReceiveNotify, LastUpdate, Lat, Like, List, Location, Lon, Message, NeibourhoodID, NeighbourhoodName, OriginalDate, OwnerAvatar, OwnerID, OwnerName, PlaceAddress, PlaceIcon, PlaceID, PlaceName, RefID, Share, Type

***

**End Point URL**: /activity/get_activities/**Token**/**ActivityType**/**Tab**/-1/**Gender**/**MinAge**/**MaxAge**/**ActivityID**/0

**Method** GET

**Description** Get feed details

**Comments**: **Tab** has to do with the tab at the top (Popular/Feed/Favorite/Following) and usually between 0-4. Gender is 0-2 with 0 being both.

***

**End Point URL**: /activity/like/**Token**/**RefID**/**ActivityType**

**Method** GET

**Description** Likes a status

**Response Values** Code, ContentID, LatestLikeUserID, LatestLikeUserName, NumberOfLike

***

**End Point URL**: /anomotion/random_anomo/**Token**

**Method** GET

**Desciption** Starts a random Game

**Comment** I didn't really explore much with the games so this may have changed in current versions

***

**End Point URL**: /anomotion/request_single_game/**Token**/**GameID**/-1

**Method** GET

**Description** Calls up a single User Game details between two users

**Response Values** AnomotionID, Avatar, BirthDate, Code, CoverPicture, Credits, FacebookID, NeighbourhoodID, NeighbourhoodName, TargetUserID, TargetUserName

***

**End Point URL**: /flag/add/**Token**/**ActivityID**

**Method** GET

**Description** Flag Post

**Comment** There's more details in the flag method I implemented but too lazy to add here.

***

**End Point URL**: /push_notification/get_notification_history/**Token**/1/1

**Method** GET

**Description** Gets the notification list

***

**End Point URL**: /user/block_user/**Token**/**UserID**

**Method** GET

**Description** Blocks and Unblocks a user.

***

**End Point URL**: /user/check_username_or_email_is_existed

**Method** POST

**Description** Check if email exists in the database.

**Variables**: 

* Name="Username" -> Value="TestUsername"
* Name="Email" -> Value = "email@email.com"

***

**End Point URL**: /user/follow/YW5AFCQOTRYSGK3BOBZN/1500
Follow User

**End Point URL**: /user/get_blocked_users/YW5AFCQOTRYSGK3BOBZN/34285
Get Blocked User List

**End Point URL**: /user/get_list_follower//BYD2K3KM4PFB4CEU2HXY/14/1
Get Followers List

**End Point URL**: /user/get_list_following//BYD2K3KM4PFB4CEU2HXY/14/1
GEt Following List

**End Point URL**: /user/get_user_info/BYD2K3KM4PFB4CEU2HXY/14
Get User Info
AboutMe, Avatar, BirthDate, CoverPhoto, Credits, Email, FacebookID, FbEmail, FullPhoto, Gender, IsFavorite, IsReported, ListIntent, NeighborhoodID, NeighborhoodName, NumberOfFollowers, NumberOfFollowing, ProfileStatus, Tags, UserID, UserName

**End Point URL**: /user/get_user_post/BYD2K3KM4PFB4CEU2HXY/14/1
Get User Posts
ActivityType, ActivityID, Avatar, BirthDate, CheckinPlaceID, CheckinPlaceName, CheckinStatus, Comment, CreatedDate, FacebookID, FromUserID, FromUserName, Gender, GiftReceiverID, GiftReceiverName, Image, IsBlock, IsBlockTarget, IsComment, IsValid, IsLike, IsReported, IsStopReceiveNotify, LastUpdate, Lat, Like, Lon, Message, NeighborhoodID, NeighborhoodName, OriginalDate, OwnerID, OwnerName, PlaceAddress, PlaceIcon, PlaceID, PlaceName, RefID, Type

**End Point URL**: /user/list_avatar/1
List Male Avatars

**End Point URL**: /user/list_avatar/2
List Female Avatars

**End Point URL**: /user/list_intent
List Intent

**End Point URL**: /user/list_interests
List Interests

**End Point URL**: /user/login/
User Login
Username="username", Password="md5_password"
About, AllowAnomotionNotice, AllowChatNotice, AllowFollowNotice, AllowLikeActivityNotice, AllowRevealNotice, AllowSendGiftNotice, Avatar, BirthDate, Code, CoverPicture, Credits, Email, FacebookID, FbEmail, FullPhoto, Gender, ListIntent, ProfileStatus, Tags, Token, UserID, UserName

**End Point URL**: /user/login_with_fb/
Login With FB
FacebookID="FbID", FbAccessToken="CA_Token", Email="email@email.com"
About, AllowAnomotionNotice, AllowChatNotice, AllowFollowNotice, AllowLikeActivityNotice, AllowRevealNotice, AllowSendGiftNotice, Avatar, BirthDate, Code, CoverPicture, Credits, Email, FacebookID, FbEmail, FullPhoto, Gender, ListIntent, ProfileStatus, Tags, Token, UserID, UserName

**End Point URL**: /user/logout/7YEVOARGMEKWND5B4F3W/34285
Logout User

**End Point URL**: /user/register
Register User
Email="email@email.com", Password="md5_password", UserName="user_name", BirthDate="1986-01-07", Gender="1", Tags="stuff", IntentIDs="1,5", Photo="crop_cau_male_5.png"
Avatar, BirthDate, code, Credits, Email, FacebookID, FbEmail, FullPhoto, Gender, IntentIDs, Photo, Token, UserID, UserName
Registering with Username requires Username value, Registering with FB requires FacebookID

**End Point URL**: /user/register_device/YW5AFCQOTRYSGK3BOBZN
Device Registration
DeviceID="ID", Platform="android"

**End Point URL**: /user/search_user/BYD2K3KM4PFB4CEU2HXY/34283/53.4630275/-113.4410933/1/0/0/0
Search User
Keyword="", IsSearchTag="0", City="Edmonton", State="AB", Country="Canada"
Avatar, BirthDate, Distance, Email, FacebookID, Gender, IsBlock, IsBlockTarget, IsFavorite, IsOnline, Lat, Lon, NeighborhoodID, NeighborhoodName, PlaceID, PlaceName, ProfileStatus, Status, Tags, UserID, UserName

**End Point URL**: /user/update/BYD2K3KM4PFB4CEU2HXY
Update Profile
BirthDate="1981-01-07", Gender="1", Tags="Random,more,", Photo="**End Point URL**: /http://anomo-sandbox.s3.amazonaws.com/Upload/crop_cau_male_5.png", CoverPhoto="**End Point URL**: /http://anomo-sandbox.s3.amazonaws.com/Upload/conver_picture_bg.png", IntentIDs="1", Photo="crop_cau_male_5.png", AboutMe="something"
Avatar, BirthDate, Distance, Email, FacebookID, Gender, IsBlock, IsBlockTarget, IsFavorite, IsOnline, Lat, Lon, NeighborhoodID, NeighborhoodName, PlaceID, PlaceName, ProfileStatus, Status, Tags, UserID, UserName

**End Point URL**: /user/update_privacy/BYD2K3KM4PFB4CEU2HXY/34283
Update Privacy Settings
AllowSendGiftNotice="0", AllowRevealNotice="0", AllowChatNotice="0", AllowAnomotionNotice="0", AllowCommentActivityNotice="0", AllowLikeActivityNotice="0", AllowFollowNotice="0"

**End Point URL**: /user/update_user_location/7YEVOARGMEKWND5B4F3W/34285/53.4630336/-113.4410239
Update Location
Cit="Edmonton", State="AB", Country="Canada"