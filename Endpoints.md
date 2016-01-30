Ok I'm adding some api endpoints in a really sloppy notation that i worked off in an email when i first started working on this. most of the queries are post requests. some are gets. you can figure it out probably. if you cant search the repositories for how i implemented it. i get lazy part way through and stop including response values. I also don't mention if there's nested arrays of values in this but those should be obvious once you get used to data. Post methods have the fields as though they were in an html form for simple test copy/pasting.

*note: version number is based on the build. v208 is the oldest that still works. These were all from v2 and probably outdated but the last list I had. Some of implementations in the code are way more detailed than these details.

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

 * Name="Content"  Value="test"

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

* Name="Username"  Value="TestUsername"
* Name="Email"  Value = "email@email.com"

***

**End Point URL**: /user/follow/**Token**/**UserID**

**Method** GET

**Description** Follows and unfollows a user

***

**End Point URL**: /user/get_blocked_users/**Token**/**UserID**

**Method** GET

**Description** Returns the list of blocked users. It used to let you check other peoples lists but I'm pretty sure that it only lets you check the UserID associated to the token used now.

***

**End Point URL**: /user/get_list_follower/**Token**/**UserID**/1

**Method** GET

**Description** Get Followers List for the given UserID

***

**End Point URL**: /user/get_list_following/**Token**/**UserID**/1

**Method** GET

**Description** Get Following List for the given UserID

***

**End Point URL**: /user/get_user_info/**Token**/**UserID**

**Method** GET

**Description** Get User Info

**Response Values** AboutMe, Avatar, BirthDate, CoverPhoto, Credits, Email, FacebookID, FbEmail, FullPhoto, Gender, IsFavorite, IsReported, ListIntent, NeighborhoodID, NeighborhoodName, NumberOfFollowers, NumberOfFollowing, ProfileStatus, Tags, UserID, UserName

**Comment** FaceBookID used to return the actual Facebook ID for the user if it was set. They changed it to a Boolean value after I pointed out that the client only checks whether there's a variable in this field when deciding whether to display the Facebook icon next to their name. They've also added a whole bunch of other values for things like whether the user is an admin or a sponsor and other random things. 

***

**End Point URL**: /user/get_user_post/**Token**/**UserID**/1

**Method** GET

**Description** Get Users Posts

**Response Values** ActivityType, ActivityID, Avatar, BirthDate, CheckinPlaceID, CheckinPlaceName, CheckinStatus, Comment, CreatedDate, FacebookID, FromUserID, FromUserName, Gender, GiftReceiverID, GiftReceiverName, Image, IsBlock, IsBlockTarget, IsComment, IsValid, IsLike, IsReported, IsStopReceiveNotify, LastUpdate, Lat, Like, Lon, Message, NeighborhoodID, NeighborhoodName, OriginalDate, OwnerID, OwnerName, PlaceAddress, PlaceIcon, PlaceID, PlaceName, RefID, Type

***

**End Point URL**: /user/list_avatar/1

**Method** GET

**Description** List Male Avatars.

***

**End Point URL**: /user/list_avatar/2

**Method** GET

**Description** List Female Avatars

***

**End Point URL**: /user/list_intent

**Method** GET

**Description** List of intents when registering a new account

***

**End Point URL**: /user/list_interests

**Method** GET

**Description** List of interests when registering a new account

***

**End Point URL**: /user/login/

**Method** POST

**Description** User login using Username/Password

**Variables**

 * Name="UserName"  Value="username"
 * Name="Password"  Value="md5_password"

**Response Values**About, AllowAnomotionNotice, AllowChatNotice, AllowFollowNotice, AllowLikeActivityNotice, AllowRevealNotice, AllowSendGiftNotice, Avatar, BirthDate, Code, CoverPicture, Credits, Email, FacebookID, FbEmail, FullPhoto, Gender, ListIntent, ProfileStatus, Tags, Token, UserID, UserName

**Comment** The password has to be hashed with MD5 encryption.

***

**End Point URL**: /user/login_with_fb/

**Method** POST

**Description** Login With Facebook 

**Variables**

 * Name="FacebookID"  Value="FbID"
 * Name="FbAccessToken" - > Value="CA_Token"
 * Name="Email" - > Value="email@email.com"

**Response Values** About, AllowAnomotionNotice, AllowChatNotice, AllowFollowNotice, AllowLikeActivityNotice, AllowRevealNotice, AllowSendGiftNotice, Avatar, BirthDate, Code, CoverPicture, Credits, Email, FacebookID, FbEmail, FullPhoto, Gender, ListIntent, ProfileStatus, Tags, Token, UserID, UserName

**Comments** I used oneall.com to do the logging in process for me and just grabbed the values I needed from that login process. The Facebook api docs weren't clear where the FbAccessToken could be found so that's why I used OneAll. None of these values are unique to the Anomo app itself so anyone can follow the instructions from OneAll to access info from logged in Facebook users. When you sign in it takes the token and logs you into which ever account the FacebookID matches for.

***

**End Point URL**: /user/logout/**Token**/**UserID**

**Method** GET

**Description** Logout the userid and token pair out and invalidate the token.

***

**End Point URL**: /user/register

**Method** POST

**Description** Register User

**Variables**

 * Name="Email"  Value="email@email.com"
 * Name="Password"  Value="md5_password"
 * Name="UserName"  Value="username"
 * Name="BirthDate"  Value="1986-01-07"
 * Name="Gender"  Value="1"
 * Name="Tags"  Value="stuff"
 * Name="IntentIDs"  Value="1,5"
 * Name="Photo"  Value="crop_cau_male_5.png"
 * Name="FullPhoto"  Value="cau_male_5.png"

**Response Values** Avatar, BirthDate, code, Credits, Email, FacebookID, FbEmail, FullPhoto, Gender, IntentIDs, Photo, Token, UserID, UserName

**Comments** Registering with Username requires Username value, Registering with FB requires FacebookID

***

**End Point URL**: /user/search_user/**Token**/**UserID/**Lat**/**Lon**/1/0/0/0

**Method** POST

**Description** Searches a user

**Variables**

 * Name="Keyword"  Value="username"
 * Name="IsSearchTag"  Value="0"
 * Name="City"  Value="Edmonton"
 * Name="State"  Value="AB"
 * Name="Country"  Value"Canada"

**Response Values** Avatar, BirthDate, Distance, Email, FacebookID, Gender, IsBlock, IsBlockTarget, IsFavorite, IsOnline, Lat, Lon, NeighborhoodID, NeighborhoodName, PlaceID, PlaceName, ProfileStatus, Status, Tags, UserID, UserName

***

**End Point URL**: /user/update/**Token**

**Method** POST

**Description** Update Profile

**Variables**

 * Name="BirthDate"  Value="1981-01-07"
 * Name="Gender"  Value="1"
 * Name="Tags"  Value="Random,more,"
 * Name="Photo"  Value="crop_cau_male_5.png"
 * Name="CoverPhoto"  "conver_picture_bg.png"
 * Name="IntentIDs"  Value="1"
 * Name="FullPhoto"  Value="cau_male_5.png"
 * Name="AboutMe"  Value="something"

**Response Values** Avatar, BirthDate, Distance, Email, FacebookID, Gender, IsBlock, IsBlockTarget, IsFavorite, IsOnline, Lat, Lon, NeighborhoodID, NeighborhoodName, PlaceID, PlaceName, ProfileStatus, Status, Tags, UserID, UserName

***

**End Point URL**: /user/update_privacy/BYD2K3KM4PFB4CEU2HXY/34283

**Method** POST

**Description** Update Privacy Settings

**Variables**

 * Name="AllowSendGiftNotice"  Value="0"
 * Name="AllowRevealNotice"  Value="0"
 * Name="AllowChatNotice"  Value="0"
 * Name="AllowAnomotionNotice"  Value="0"
 * Name="AllowCommentActivityNotice"  Value="0"
 * Name="AllowLikeActivityNotice"  Value="0"
 * Name="AllowFollowNotice"  Value="0"

***

**End Point URL**: /user/update_user_location/**Token**/**UserID**/**Lat**/**Lon**/

**Method** POST

**Description** Update Location

**Variables**

 * Name="City"  Value="Edmonton"
 * Name="State"  Value ="AB"
 * Name="Country"  Value="Canada"

**Comments** You can set the Lan and Lon to just about anything you want as that only affects where you're listed when you come up in the user find search. What shows up in the client is the City value. So you can set your location right next to someone and change your city value to something like "Right Next To You" if you wanted.