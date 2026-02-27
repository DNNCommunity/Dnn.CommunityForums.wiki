# Tokens


You can inject values using standard DNN tokens using the following prefixes:
- [USER:\*]
  - (Use [FORUMAUTHORUSER:\*] in post (topic/reply) templates to inject values using DNN [USER] tokens for user in context of author. In other words, [USER:USERNAME] injects the username of the user viewing the page, while [FORUMAUTHORUSER:USERNAME] injects username of the author of the post.
- [PROFILE:\*]
  - (Use [FORUMAUTHORPROFILE:\*] in post (topic/reply) templates to inject values using DNN [PROFILE] tokens for user in context of author. In other words, [PROFILE:x] injects the x of the user viewing the page, while [FORUMAUTHORPROFILE:x] injects x of the author of the post.
- [MEMBERSHIP:\*]
  - (Use [FORUMAUTHORMEMBERSHIP:\*] in post (topic/reply) templates to inject values using DNN [MEMBERSHIP] tokens for user in context of author. In other words, [MEMBERSHIP:x] injects the x of the user viewing the page, while [FORUMAUTHORMEMBERSHIP:x] injects x of the author of the post.

- [TAB:\*]
- [MODULE:\*]
- [PORTAL:\*]
 
Inject resource tokens:
- [RESX:\*]

## Diagrams

### ForumView
![Tokens Forum View2](img/Tokens-ForumView2.png)

### TopicsView
![Tokens Topics View](img/Tokens-TopicsView.png)

### TopicView
![Tokens Topic View2](img/Tokens-TopicView2.png)

## Forum User ([FORUMUSER:\*])

Any standard DNN user token can be used: [PROFILE:\*], [USER:\*], [MEMBERSHIP:\*]

In addition, these user tokens are specific to DNN Community Forums:

|Token | Description | Template Example | Used in Templates |
| -------------------------- | - |- |- |
| [FORUMUSER:AVATAR]||
| [FORUMUSER:USERPROFILELINK]||
| [FORUMUSER:USERCAPTION]|The caption for a user.|
| [FORUMUSER:SIGNATURE]|The user's signature.||[TopicView](Topic-View-Template)|
| [FORUMUSER:DISPLAYNAME]|DNN user's display name for registered users. User-entered name for anonymous forum users, if feature enabled. |
| [FORUMUSER:DATECREATED]||
| [FORUMUSER:DATEUPDATED]||
| [FORUMUSER:DATELASTPOST]||
| [FORUMUSER:DATELASTREPLY]||
| [FORUMUSER:DATELASTACTIVITY]||
| [FORUMUSER:POSTCOUNT]|The total number of topics and replies created by a user.|
| [FORUMUSER:REPLYCOUNT]|The total number of replies created by a user.|
| [FORUMUSER:TOPICCOUNT]|The total number of topics created by a user.|
| [FORUMUSER:VIEWCOUNT]||
| [FORUMUSER:ANSWERCOUNT]||
| [FORUMUSER:REWARDPOINTS]||
| [FORUMUSER:TOTALPOINTS]||
| [FORUMUSER:RANKDISPLAY]|Displays the picture representing a user'�'s rank.||[TopicView](Topic-View-Template)|
| [FORUMUSER:RANKNAME]|The name of a users rank.||[TopicView](Topic-View-Template)|
| [FORUMUSER:USERSTATUS]||[TopicView](Topic-View-Template)|
| [FORUMUSER:USERSTATUSCSS]||
| [FORUMUSER:BADGES]|Displays badges awarded to user (new in 09.01.00); use \[FORUMUSER:BADGES:nn\] where nn is number of badges to display; otherwise 5 badges will display|[UserBadge](User-Badge-Template)|[ProfileInfo](Profile-Info-Template)

## Forum Author ([FORUMAUTHOR:\*])

Any standard DNN user token can be used: 
- [FORUMAUTHORPROFILE:\*] for [PROFILE:\*]
- [FORUMAUTHORUSER:\*] for [USER:\*]
- [FORUMAUTHORMEMBERSHIP:\*] for [MEMBERSHIP:\*]

In addition, these user tokens are specific to DNN Community Forums:

|Token | Description | Sample Value | Template Example | Used in Templates |
| -------------------------- | - | - |- |- |
| [FORUMAUTHOR:AVATAR]|||
| [FORUMAUTHOR:USERPROFILELINK]|||
| [FORUMAUTHOR:USERCAPTION]|The caption for a user.||
| [FORUMAUTHOR:SIGNATURE]|The user�s signature.|||[TopicView](Topic-View-Template)|
| [FORUMAUTHOR:DISPLAYNAME]|DNN user's display name for registered users. User-entered name for anonymous forum users, if feature enabled. | user1|
| [FORUMAUTHOR:DATECREATED]|||
| [FORUMAUTHOR:DATEUPDATED]|||
| [FORUMAUTHOR:DATELASTPOST]|||
| [FORUMAUTHOR:DATELASTREPLY]|||
| [FORUMAUTHOR:DATELASTACTIVITY]|||
| [FORUMAUTHOR:POSTCOUNT]|The total number of topics and replies created by a user.||
| [FORUMAUTHOR:REPLYCOUNT]|The total number of replies created by a user.||
| [FORUMAUTHOR:TOPICCOUNT]|The total number of topics created by a user.||
| [FORUMAUTHOR:VIEWCOUNT]|||
| [FORUMAUTHOR:ANSWERCOUNT]|||
| [FORUMAUTHOR:REWARDPOINTS]|||
| [FORUMAUTHOR:TOTALPOINTS]|||
| [FORUMAUTHOR:RANKDISPLAY]|Displays the picture representing a user�s rank.|||[TopicView](Topic-View-Template)|
| [FORUMAUTHOR:RANKNAME]|The name of a users rank.|||[TopicView](Topic-View-Template)|
| [FORUMAUTHOR:USERSTATUS]|Shows if a user is online or offline.|||[TopicView](Topic-View-Template)|
| [FORUMAUTHOR:USERSTATUSCSS]|||
| [FORUMAUTHOR:BADGES]|Displays badges awarded to user (new in 09.01.00); use \[FORUMAUTHOR:BADGES:nn\] where nn is number of badges to display; otherwise 5 badges will display|[UserBadge](User-Badge-Template)|[ProfileInfo](Profile-Info-Template)




## Forum Group ([FORUMGROUP:\*])
|Token | Description | Template Example | Used in Templates |
| -------------------------- | - | - |- |
| [FORUMGROUP:GROUPID] |Inserts database key for forum group. Use with bootstrap or JavaScript as a target.|`<a class="bs-collapse" data-toggle="collapse" href="#forum-group-[FORUMGROUP:FORUMGROUPID]" role="button" data-bs-toggle="collapse"> `
| [FORUMGROUP:FORUMGROUPID] (same as [FORUMGROUP:GROUPID]) |Inserts database key for forum group. Use with bootstrap or JavaScript as a target.|`<a class="bs-collapse" data-toggle="collapse" href="#forum-group-[FORUMGROUP:FORUMGROUPID]" role="button" data-bs-toggle="collapse"> `
| [FORUMGROUP:GROUPLINK] | |
| [FORUMGROUP:FORUMGROUPLINK] (same as [FORUMGROUP:GROUPLINK]) ||
| [FORUMGROUP:NAME]|Inserts name of the forum group|
| [FORUMGROUP:GROUPNAME] (same as [FORUMGROUP:NAME])|Inserts name of the forum group|
| [FORUMGROUP:FORUMGROUPNAME] (same as [FORUMGROUP:NAME])|Inserts name of the forum group|
| [FORUMGROUP:GROUPCOLLAPSE]||
| [FORUMGROUP:THEMELOCATION]||


## Forum ([FORUM:\*])

|Token | Description |  Template Example | Used in Templates |
| -------------------------- | - |- | - |
| [FORUM:FORUMID]      |||
| [FORUM:FORUMDESCRIPTION]|The description of each forum.|  |   [ForumView](Forum-View-Template), [TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template)|
| [FORUM:FORUMNAME]        |The name of the forum.||   [ForumView](Forum-View-Template), [TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template)|
| [FORUM:FORUMNAMENOLINK] (same as [FORUM:FORUMNAME]) |The name of the forum.||   [ForumView](Forum-View-Template), [TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template)|
| [FORUM:FORUMGROUPID]   ||   
| [FORUM:FORUMLINK]          |The hyperlink to the forum. |   |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template)|
| [FORUM:FORUMURL] (same as [FORUM:FORUMLINK]) |The hyperlink to the forum. |   |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template)|
| [FORUM:FORUMMAINLINK]        |The link to the main forum view.||[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|  
| [FORUM:GROUPLINK] (same as [FORUMGROUP:GROUPLINK]) | The link to the forum group.||[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|
| [FORUM:GROUPNAME] (same as [FORUMGROUP:NAME])|Inserts name of the forum group|
| [FORUM:FORUMICON]|Inserts an icon showing status of the forum  (indicates read entries).||[ForumView](Forum-View-Template)|
| [FORUM:FORUMICONCSS]|FontAwesome icon showing status of the forum (indicates read entries).||[ForumView](Forum-View-Template)|
| [FORUM:FORUMGROUPNAME] (same as [FORUMGROUP:NAME])|Inserts name of the forum group|
| [FORUM:FORUMGROUPLINK] (same as [FORUMGROUP:GROUPLINK]) ||
| [FORUM:LASTPOSTID]                      |The id of the latest post|   |
| [FORUM:LASTPOSTDATE]                      ||  
| [FORUM:LASTPOSTSUBJECT]             ||
| [FORUM:LASTPOSTSUBJECT:nnn]   ||
| [FORUM:LASTPOSTUSERID]                      ||   
| [FORUM:LASTPOSTUSERNAME]                      ||  
| [FORUM:LASTPOSTFIRSTNAME]                      ||   
| [FORUM:LASTPOSTLASTNAME]                      ||    
| [FORUM:LASTPOSTDISPLAYNAME]                      ||  
| [FORUM:LASTPOSTAUTHORDISPLAYNAME] (same as [FORUM:LASTPOSTAUTHORDISPLAYNAMELINK])||
| [FORUM:LASTPOSTAUTHORDISPLAYNAMELINK] ||
| [FORUM:MODLINK]         ||
| [FORUM:PARENTFORUMID]   ||   
| [FORUM:PARENTFORUMLINK] ||   
| [FORUM:PARENTFORUMNAME] ||   
| [FORUM:RSSLINK]         ||   
| [FORUM:SOCIALGROUPID]   ||   
| [FORUM:STATUSCSSCLASS] |CSS class indicating status of a forum. See [Status-CSS-Class-Token](Status-CSS-Class-Token) || 
| [FORUM:SUBSCRIBERCOUNT] |Shows number of subscribers to a forum (new in 07.00.10)||  [ForumView](Forum-View-Template), [TopicsView](Topics-View-Template), [TopicView](Topic-View-Template)|
| [FORUM:SUBSCRIBEONCLICK] |Injects the UI code used to subscribe/unsubscribe to a forum (new in 09.01.00)||  [ForumView](Forum-View-Template), [TopicsView](Topics-View-Template), [TopicView](Topic-View-Template)|
| [FORUM:SUBSCRIBED] |Returns true/false if subscribed to a forum (new in 09.01.00)||  [ForumView](Forum-View-Template), [TopicsView](Topics-View-Template), [TopicView](Topic-View-Template)|
| [FORUM:SUBSCRIBE-UNSUBSCRIBE-LABEL] |Renders \[RESX:Subscribe\] or \[RESX:Unsubscribe\] based on user's subscription status (new in 09.01.00)||  [ForumView](Forum-View-Template), [TopicsView](Topics-View-Template), [TopicView](Topic-View-Template)|
| [FORUM:SUBSCRIBE-UNSUBSCRIBE-CSSCLASS] |Renders dnnPrimaryAction (for subscribe button) or dnnSecondaryAction (for an unsubscribe button) based on user's subscription status (new in 09.01.00)||  [ForumView](Forum-View-Template), [TopicsView](Topics-View-Template), [TopicView](Topic-View-Template)|
| [FORUM:TOTALREPLIES]  |The total number of replies in a forum.||[ForumView](Forum-View-Template)|
| [FORUM:TOTALTOPICS]   |The total number of topics in a forum.||[ForumView](Forum-View-Template)|
| [FORUM:THEMELOCATION]||
| [FORUM:TOOLBAR-SEARCHTEXT] |Injects the text resource [RESX:SearchSingleForum]. | `Search Single Forum`|  `[FORUM:TOOLBAR-SEARCHTEXT\|<span class="dcf-search-link-text">{0}</span>]`|[ToolbarSearchPopup](ToolbarSearchPopup-Template)|

## Topic ([FORUMTOPIC:\*])
|Token | Description | Template Example | Used in Templates |
| -------------------------- | -|- |-|
|[FORUMTOPIC:POSTID]  | | | 
|[FORUMTOPIC:TOPICID]  | | | 
|[FORUMTOPIC:CONTENTID]  | | | 
|[FORUMTOPIC:FORUMID]  | | | |
|[FORUMTOPIC:SUBJECT]  | | |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template),[QuickReply](Quick-Reply-Template) (New in 08.00.00)|
|[FORUMTOPIC:SUBJECTLINK]  | | |
|[FORUMTOPIC:LASTREADURL]   | | |
|[FORUMTOPIC:LASTREPLYURL]   | | |
|[FORUMTOPIC:LASTPOSTURL]   | | |
|[FORUMTOPIC:BODYTITLE]  | | |
|[FORUMTOPIC:SUMMARY]   | | ||
|[FORUMTOPIC:SUMMARY:NNN]   | | |
|[FORUMTOPIC:BODY]  | | | |
|[FORUMTOPIC:BODY:NNN]  | | | |
|[FORUMTOPIC:LASTREPLYID]  | | | |
|[FORUMTOPIC:REPLYCOUNT]  | | | |
|[FORUMTOPIC:VIEWCOUNT]  | | | |
|[FORUMTOPIC:SUBSCRIBERCOUNT]  | | | |
|[FORUMTOPIC:STATUS]  | | | |
|[FORUMTOPIC:STATUSID]  | | | |
|[FORUMTOPIC:PREVIOUSTOPIC]  | | | |
|[FORUMTOPIC:PREVIOUSTOPICLINK]  | | | |
|[FORUMTOPIC:NEXTTOPIC]  | | | |
|[FORUMTOPIC:NEXTTOPICLINK]  | | | |
|[FORUMTOPIC:RATING]  | | | |
|[FORUMTOPIC:TOPICURL]  | | | |
|[FORUMTOPIC:FORUMURL]  | | | |
|[FORUMTOPIC:LINK]  | | | |
|[FORUMTOPIC:URL]  | | | |
|[FORUMTOPIC:DATECREATED]  |The date the topic was created. | |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|
|[FORUMTOPIC:DATEUPDATED] |The date the topic was updated. | |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|
|[FORUMTOPIC:MODIPADDRESS]  | | | |
|[FORUMTOPIC:MODEDITDATE]  | | | |
|[FORUMTOPIC:LASTPOSTDATE]  | | | |
|[FORUMTOPIC:EDITDATE]  | | | |
|[FORUMTOPIC:AUTHORID]  | | | |
|[FORUMTOPIC:AUTHORNAME]  | | | |
|[FORUMTOPIC:AUTHORDISPLAYNAME]  | | | |
|[FORUMTOPIC:AUTHORDISPLAYNAMELINK]  | | | |
|[FORUMTOPIC:AUTHORFIRSTNAME]  | | | |
|[FORUMTOPIC:AUTHORLASTNAME]  | | | |
|[FORUMTOPIC:AUTHOREMAIL]  | | | |
|[FORUMTOPIC:LASTREPLYAUTHORID]  | | | 
|[FORUMTOPIC:LASTREPLYAUTHORNAME]  | | | 
|[FORUMTOPIC:LASTREPLYAUTHORDISPLAYNAME]  | | | 
|[FORUMTOPIC:LASTREPLYDISPLAYNAME]  | | | 
|[FORUMTOPIC:LASTREPLYAUTHORFIRSTNAME]  | | | 
|[FORUMTOPIC:LASTREPLYAUTHORLASTNAME]  | | | 
|[FORUMTOPIC:LASTREPLYAUTHOREMAIL]  | | | 
|[FORUMTOPIC:LASTPOSTSUBJECT]  | | |[TopicsView](Topics-View-Template)|
|[FORUMTOPIC:LASTPOSTSUBJECT:nnn]  | | |[TopicsView](Topics-View-Template)|
|[FORUMTOPIC:LASTPOSTAUTHORDISPLAYNAME]  | The user who made the last post.| |[TopicsView](Topics-View-Template)|
|[FORUMTOPIC:LASTPOSTAUTHORDISPLAYNAMELINK]  |The user who made the last post | |[TopicsView](Topics-View-Template)|
|[FORUMTOPIC:STATUSCSSCLASS]  | CSS class indicating status of a topic. See [Status-CSS-Class-Token](Status-CSS-Class-Token)| |
|[FORUMTOPIC:POSTICON]  |The icon a user chooses for their topic.  ||[TopicsView](Topics-View-Template)|
|[FORUMTOPIC:POSTICONCSS]  | |  
|[FORUMTOPIC:ICONPINNED]  | | 
|[FORUMTOPIC:ICONUNPINNED]  | | 
|[FORUMTOPIC:ICONLOCKED]  | | 
|[FORUMTOPIC:ICONUNLOCKED]  | | 
| [FORUMTOPIC:SUBSCRIBEONCLICK] |Injects the UI code used to subscribe/unsubscribe to a topic (new in 09.01.00)|| [TopicsView](Topics-View-Template), [TopicView](Topic-View-Template)|
| [FORUMTOPIC:SUBSCRIBED] |Returns true/false if subscribed to a forum (new in 09.01.00)||  [TopicsView](Topics-View-Template), [TopicView](Topic-View-Template)|
| [FORUMTOPIC:SUBSCRIBE-UNSUBSCRIBE-LABEL] |Renders \[RESX:Subscribe\] or \[RESX:Unsubscribe\] based on user's subscription status (new in 09.01.00)|| [TopicsView](Topics-View-Template), [TopicView](Topic-View-Template)|
| [FORUMTOPIC:SUBSCRIBE-UNSUBSCRIBE-CSSCLASS] |Renders dnnPrimaryAction (for subscribe button) or dnnSecondaryAction (for an unsubscribe button) based on user's subscription status (new in 09.01.00)|| [TopicsView](Topics-View-Template), [TopicView](Topic-View-Template)|

## Topic Actions ([FORUMTOPIC:ACTIONxxxxONCLICK])
Note: All of these tokens render a UI element, and apply the DNN Community Forums security. For example, even if you have [FORUMTOPIC:ACTIONDELETEONCLICK] in a template, the delete UI element is only rendered when the user viewing the page as the appropriate security access to delete.

|Token | Description | Template Example | Used in Templates |
| -------------------------- | - |- |-|
| [FORUMTOPIC:ACTIONEDITONCLICK] | Injects the UI code used to edit a topic.  |[FORUMTOPIC:ACTIONEDITONCLICK\|`<a href="{0}" title="[RESX:EditTopic]"><i class="fa fa-pencil-square-o fa-fw fa-blue"></i></a>]`| [TopicActions](TopicActions-Template)|
| [FORUMTOPIC:ACTIONQUICKEDITONCLICK] | Injects the UI code used to set various topic options.|[FORUMTOPIC:ACTIONQUICKEDITONCLICK\|`<a href="javascript:void(0)" title="[RESX:TopicQuickEdit]" onclick="{0}"><i class="fa fa-cog fa-fw fa-blue"></i></a>]` |  [TopicActions](TopicActions-Template)|
| [FORUMTOPIC:ACTIONREPLYONCLICK]| Injects the UI code used to reply to a topic.   | |  [TopicActions](TopicActions-Template)|
| [FORUMTOPIC:ACTIONQUOTEONCLICK]|  Injects the UI code used to quote from a topic when creating a reply.| |   [TopicActions](TopicActions-Template)|
| [FORUMTOPIC:ACTIONDELETEONCLICK]|  Injects the UI code used to delete a topic and its replies.  |[FORUMTOPIC:ACTIONDELETEONCLICK\|`<a href="javascript:void(0)" onclick="{0}" style="vertical-align: middle;" title="[RESX:DeleteTopic]"><i class="fa fa-trash-o fa-fw fa-blue"></i></a>]` |  [TopicActions](TopicActions-Template)|
| [FORUMTOPIC:ACTIONMOVEONCLICK] (applies to topic thread [original topic and replies])|  Injects the UI code used to move a topic thread.  |[FORUMTOPIC:ACTIONMOVEONCLICK\|`<a href="javascript:void(0)" onclick="{0}" title="[RESX:MoveTopic]" style="vertical-align: middle;"><i class="fa fa-exchange fa-rotate-90 fa-blue"></i></a>]`|  [TopicActions](TopicActions-Template)|
| [FORUMTOPIC:ACTIONLOCKONCLICK] (applies to topic thread [original topic and replies])|  Injects the UI code used to lock a topic. | [FORUMTOPIC:ACTIONLOCKONCLICK\|`<a href="javascript:void(0)" class="dcf-topic-lock-outer" onclick="{0}" title="[RESX:LockTopic]" style="vertical-align: middle;"><i class="fa fa-lock fa-fw fa-blue dcf-topic-lock-inner"></i></a>]`|  [TopicActions](TopicActions-Template)|
| [FORUMTOPIC:ACTIONUNLOCKONCLICK] (applies to topic thread [original topic and replies])|  Injects the UI code used to unlock a topic.|  [FORUMTOPIC:ACTIONUNLOCKONCLICK\|`<a href="javascript:void(0)" class="dcf-topic-lock-outer" onclick="{0}" title="[RESX:UnLockTopic]" style="vertical-align: middle;"><i class="fa fa-unlock fa-fw fa-blue dcf-topic-lock-inner"></i></a>]` |  [TopicActions](TopicActions-Template)|
| [FORUMTOPIC:ACTIONPINONCLICK] (applies to topic thread [original topic and replies])| Injects the UI code used to pin a topic.  | [FORUMTOPIC:ACTIONPINONCLICK\|`<a href="javascript:void(0)" class="dcf-topic-pin-outer" onclick="{0}" title="[RESX:PinTopic]" style="vertical-align: middle;"><i class="fa fa-thumb-tack fa-fw fa-blue dcf-topic-pin-pin dcf-topic-pin-inner"></i></a>]`|  [TopicActions](TopicActions-Template)|
| [FORUMTOPIC:ACTIONUNPINONCLICK]  (applies to topic thread [original topic and replies])| Injects the UI code used to unpin a topic.| [FORUMTOPIC:ACTIONUNPINONCLICK\|`<a href="javascript:void(0)" class="dcf-topic-pin-outer" onclick="{0}" title="[RESX:UnPinTopic]" style="vertical-align: middle;"><i class="fa fa-thumb-tack fa-fw fa-blue dcf-topic-pin-pin dcf-topic-pin-inner"></i></a>]`|  [TopicActions](TopicActions-Template)|

## Post (topic and/or reply) ([FORUMPOST:\*])
|Token | Description |Template Example | Used in Templates |
| -------------------------- |  - |- | -|
|[FORUMPOST:POSTID]  |The id of the individual post. | |[TopicView](Topic-View-Template)|
|[FORUMPOST:TOPICID]  |The id of the originating topic. | |
|[FORUMPOST:REPLYID] (only applies to replies) | The id of the originating topic.| | 
|[FORUMPOST:REPLYTOID]  | Not currently used | | 
|[FORUMPOST:CONTENTID]  | | | 
|[FORUMPOST:SUBJECT]  | | |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template), [QuickReply](Quick-Reply-Template) (New in 08.00.00)|
|[FORUMPOST:SUBJECT:nnn]  | | |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template), [QuickReply](Quick-Reply-Template) (New in 08.00.00)|
|[FORUMPOST:SUMMARY]  | | ||
|[FORUMPOST:SUMMARY:nnn]  | | |
|[FORUMPOST:BODY]  | Inserts the body of a post.| |[SubscribedEmail](Email-Template), [QuickReply](Quick-Reply-Template)|
|[FORUMPOST:BODY:nnn]  |Inserts the body of a post. Use nnn (digits) for first nnn characters.  | |[SubscribedEmail](Email-Template), [QuickReply](Quick-Reply-Template)|
|[FORUMPOST:AUTHORID]  | The database key of the author of the post or reply.| | |
|[FORUMPOST:AUTHORNAME]  | The database key of the author of the post or reply.| | |
|[FORUMPOST:AUTHORDISPLAYNAME]  |The display name of the author of the post or reply. | ||
|[FORUMPOST:AUTHORFIRSTNAME]  | The first name of the author of the post or reply.| | |
|[FORUMPOST:AUTHORLASTNAME]  | The last name of the author of the post or reply.| | |
|[FORUMPOST:AUTHOREMAIL]  | The email of the author of the post or reply.| | |
|[FORUMPOST:STATUSCSSCLASS]  | CSS class indicating status of a topic or reply. See [Status-CSS-Class-Token](Status-CSS-Class-Token)| | |
|[FORUMPOST:POSTICON]  | | | |
|[FORUMPOST:POSTICONCSS]  | |  ||
|[FORUMPOST:DATECREATED]  |The date the topic was created. | |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|
|[FORUMPOST:DATEUPDATED] |The date the topic was updated. | |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|
|[FORUMPOST:MODIPADDRESS]  |The IP address of the user. Only visible by moderators. | |[TopicView](Topic-View-Template)|
|[FORUMPOST:MODEDITDATE]  | | | |
|[FORUMPOST:EDITDATE]  | | | |
|[FORUMPOST:SELECTEDANSWER] | | ||

## Post Actions (topic and/or reply) ([FORUMPOST:ACTIONxxxxONCLICK])
Note: All of these tokens render a UI element, and apply the DNN Community Forums security. For example, even if you have [FORUMPOST:ACTIONDELETEONCLICK] in a template, the delete UI element is only rendered when the user viewing the page as the appropriate security access to delete.

|Token | Description | Template Example | Used in Templates |
| -------------------------- | - |- |-|
| [FORUMPOST:ACTIONEDITONCLICK] |  Injects the UI code used to edit a post. |[FORUMPOST:ACTIONEDITONCLICK\|`<li onclick="window.location.href='{0}';" title="[RESX:Edit]"><i class="fa fa-pencil fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:Edit]</span></li>]`|  [PostActions](PostActions-Template)|
| [FORUMPOST:ACTIONREPLYONCLICK]|  Injects the UI code used to reply to a post. |[FORUMPOST:ACTIONREPLYONCLICK\|`<li onclick="window.location.href='{0}';" title="[RESX:Reply]"><i class="fa fa-reply fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:Reply]</span></li>]`|  [PostActions](PostActions-Template)|
| [FORUMPOST:ACTIONQUOTEONCLICK]|  Injects the UI code used to quote from a post when creating a reply. |[FORUMPOST:ACTIONQUOTEONCICK\|`<li onclick="window.location.href='{0}';" title="[RESX:Quote]"><i class="fa fa-quote-left fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:Quote]</span></li>]` |  [PostActions](PostActions-Template)|
| [FORUMPOST:ACTIONDELETEONCLICK]| Injects the UI code used to delete a post. |[FORUMPOST:ACTIONDELETEONCLICK\|`<li onclick="{0}" title="[RESX:Delete]"><i class="fa fa-trash-o fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:Delete]</span></li>]` |  [PostActions](PostActions-Template)|
| [FORUMPOST:ACTIONMOVEONCLICK] (applies to topic thread [original topic and replies])|  Injects the UI code used to move a topic thread.  |[FORUMPOST:ACTIONMOVEONCLICK\|`<li onclick="{0}" title="[RESX:Move]"><i class="fa fa-exchange fa-rotate-90 fa-blue"></i><span class="dcf-link-text">[RESX:Move]</span></li>]` |  [PostActions](PostActions-Template)|
| [FORUMPOST:ACTIONLOCKONCLICK] (applies to topic thread [original topic and replies])|  Injects the UI code used to lock a topic.| [FORUMPOST:ACTIONLOCKONCLICK\|`<li onclick="{0}" title="[RESX:LockTopic]" class="dcf-topic-lock-outer"><i class="fa fa-lock fa-fm fa-blue dcf-topic-lock-inner"></i><span class="dcf-topic-lock-text dcf-link-text">[RESX:Lock]</span></li>]` |  [PostActions](PostActions-Template)|
| [FORUMPOST:ACTIONUNLOCKONCLICK] (applies to topic thread [original topic and replies])|  Injects the UI code used to unlock a topic.  | [FORUMPOST:ACTIONUNLOCKONCLICK\|`<li onclick="{0}" title="[RESX:UnLockTopic]" class="dcf-topic-lock-outer"><i class="fa fa-unlock fa-fm fa-blue dcf-topic-lock-inner"></i><span class="dcf-topic-lock-text dcf-link-text">[RESX:UnLock]</span></li>]`|  [PostActions](PostActions-Template)|
| [FORUMPOST:ACTIONPINONCLICK] (applies to topic thread [original topic and replies])| Injects the UI code used to pin a topic. | [FORUMPOST:ACTIONPINONCLICK\|`<li onclick="{0}" title="[RESX:PinTopic]" class="dcf-topic-pin-outer"><i class="fa fa-thumb-tack fa-fm fa-blue dcf-topic-pin-unpin dcf-topic-pin-inner"></i><span class="dcf-topic-pin-text dcf-link-text">[RESX:Pin]</span></li>]` |  [PostActions](PostActions-Template)|
| [FORUMPOST:ACTIONUNPINONCLICK] (applies to topic thread [original topic and replies])| Injects the UI code used to unpin a topic. | [FORUMPOST:ACTIONUNPINONCLICK\|`<li onclick="{0}" title="[RESX:UnPinTopic]" class="dcf-topic-pin-outer"><i class="fa fa-thumb-tack fa-fm fa-blue dcf-topic-pin-unpin dcf-topic-pin-inner"></i><span class="dcf-topic-pin-text dcf-link-text">[RESX:UnPin]</span></li>]`|  [PostActions](PostActions-Template)|
| [FORUMPOST:ACTIONBANONCLICK]|  Injects the UI code used to remove offensive posts and unauthorize the author's DNN account. | [FORUMPOST:ACTIONBANONCLICK\|`<li onclick="window.location.href='{0}';" title="[RESX:Ban]"><i class="fa fa-ban fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:Ban]</span></li>]`|  [PostActions](PostActions-Template)|
| [FORUMPOST:ACTIONALERTONCLICK]|  Injects the UI code for users to press to report a post.| [FORUMPOST:ACTIONALERTONCLICK\|`<li onclick="window.location.href='{0}';" title="[RESX:Alert]"><i class="fa fa-bell-o fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:Alert]</span></li>]` |  [PostActions](PostActions-Template)|
| [FORUMPOST:ACTIONMARKANSWERONCLICK] (applies only to replies)| Injects the UI code that users press to answer the topic's question. |[FORUMPOST:ACTIONMARKANSWERONCLICK\|`<li onclick="{0}" title="[RESX:Status:SelectAnswer]" class="af-markanswer">[RESX:Status:SelectAnswer]</li>]` |   [PostActions](PostActions-Template)|


## Post Like (topic and/or reply) ([FORUMLIKE:\*])
|Token | Description | Template Example | Used in Templates |
| -------------------------- | - |- | -|
|[FORUMLIKE:POSTID]  |The id of the liked post. | | |
|[FORUMLIKE:TOPICID]  |The id of the originating topic of the liked post. | | |
|[FORUMLIKE:REPLYID] (only applies to replies) | The id of the originating topic of the liked post.| ||
|[FORUMLIKE:CONTENTID]  | The internal content id of the liked content. | | |
|[FORUMLIKE:LIKECOUNT]  | Number of likes for the post.| | |
|[FORUMLIKE:ISLIKED]  | Boolean if viewing user likes the post.| | |
|[FORUMLIKE:AUTHORID]  | The database key of the author of the post or reply.| | |
|[FORUMLIKE:AUTHORNAME]  | The username the author of the post or reply.| | |
|[FORUMLIKE:AUTHORDISPLAYNAME]  |The display name of the author of the post or reply. | | |
|[FORUMLIKE:AUTHORDISPLAYNAMELINK]  |Profile link to the author of the post or reply. | | |
|[FORUMLIKE:AUTHORFIRSTNAME]  | The first name of the author of the post or reply.| | |
|[FORUMLIKE:AUTHORLASTNAME]  | The last name of the author of the post or reply.| | |
|[FORUMLIKE:AUTHOREMAIL]  | The email of the author of the post or reply.| | |
|[FORUMLIKE:USERID]  | The database key of the user who liked the post or reply.| | |
|[FORUMLIKE:USERNAME]  | The username the user who liked the post or reply.| | |
|[FORUMLIKE:USERDISPLAYNAME]  |The display name of the user who liked the post or reply. | | |
|[FORUMLIKE:USERDISPLAYNAMELINK]  |Profile link to the user who liked the post or reply. | | |
|[FORUMLIKE:USERFIRSTNAME]  | The first name of the user who liked the post or reply.| | |
|[FORUMLIKE:USERLASTNAME]  | The last name of the user who liked the post or reply.| | |
|[FORUMLIKE:USEREMAIL]  | The email of the user who liked the post or reply.| | |

## User Badge ([BADGE:\*])

|Token | Description | Used in Templates |
| -------------------------- | - | -|
|[BADGE:ID] |The (internal) primary key id of the badge. | 
|[BADGE:NAME] |The name of the badge. | [UserBadge](User-Badge-Template)|
|[BADGE:AWARDCOUNT] |The number of times the user has earned this badge. | [UserBadge](User-Badge-Template)|
|[BADGE:DESCRIPTION] |The (longer) description of the badge. | [UserBadge](User-Badge-Template)|
|[BADGE:IMAGEMARKUP] |HTML markup to display with the badge.| [UserBadge](User-Badge-Template)|
|[BADGE:IMAGEURL] |The URL of the badge image; use \[BADGE:IMAGEURL:nn\] where nn is width/height to display. | [UserBadge](User-Badge-Template)|
|[BADGE:DATEASSIGNED] |The date/time the badge was assigned to the user. | [UserBadge](User-Badge-Template)|

## Email Notification Tokens 
|Token | Description | Template Example | Used in Templates |
| -------------------------- | - |- |-|
|[NEWPOST] |If a new posting (not a reply), inserts 'a new post'. For replies, use [NEWREPLY]. For either, use [NEWPOST][NEWREPLY] and the correct one will be substituted. (New in 07.00.05) | | [SubscribedEmail](Email-Template)|
|[NEWREPLY] |If a reply, inserts 'a new reply'. For new posts, use [NEWPOST]. For either, use [NEWPOST][NEWREPLY] and the correct one will be substituted. (New in 07.00.05) | |[SubscribedEmail](Email-Template)|
|[POSTEDTO] |If a new posting (not a reply), inserts 'posted to'. For replies, use [REPLIEDTO]. For either, use [POSTEDTO][REPLIEDTO] and the correct one will be substituted. (New in 07.00.05) | |[SubscribedEmail](Email-Template)|
|[POSTEDORREPLIEDTO] |If a new posting (not a reply), inserts 'posted'; for a reply, inserts 'replied to'. (New in 07.00.07)| |  |[SubscribedEmail](Email-Template)|
|[REPLIEDTO] |If a reply, inserts 'replied to'. For new posts, use [POSTEDTO]. For either, use [POSTEDTO][REPLIEDTO] and the correct one will be substituted. (New in 07.00.05) | |[SubscribedEmail](Email-Template)|
|[SUBSCRIBEDFORUM]|Inserts the words 'Subscribed Forum'. (New in 07.00.05) | |[SubscribedEmail](Email-Template)|
|[SUBSCRIBEDFORUMNAME]|Inserts 'Subscribed Forum `{forumname}`'. (New in 07.00.05)  | |[SubscribedEmail](Email-Template)|
|[SUBSCRIBEDFORUMORTOPICSUBJECTFORUMNAME]|"Topic `{subject}` on Subscribed Forum `{forumname}`" (if a forum subscriber) or "Subscribed Topic `{subject}` on Forum `{forumname}`" (if a topic subscriber). (New in 07.00.07) |  |[SubscribedEmail](Email-Template)|
|[SUBSCRIBEDTOPIC]|Inserts the words 'Subscribed Topic'. (New in 07.00.05) |  |[SubscribedEmail](Email-Template)|
|[SUBSCRIBEDTOPICSUBJECT]|Inserts 'Subscribed Topic `{subject}`'. (New in 07.00.05)  |  |[SubscribedEmail](Email-Template)|
|[SUBSCRIBEDTOPICFORUMNAME]|Inserts 'Subscribed Topic `{subject}` on Forum `{forumname}`'. (New in 07.00.05)  |  |[SubscribedEmail](Email-Template)|

## Toolbar Tokens 

|Token | Description | Sample Value | Template Example | Used in Templates |
| -------------------------- | - | - |- |-|
| [DCF:TOOLBAR-FORUMS-ONCLICK] |Injects the UI code used to load the main forum "home" page.  | `https://localhost/en-us/Forums`|  `[DCF:TOOLBAR-FORUMS-ONCLICK\|<a href="{0}"><i class="fa fa-home fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:FORUMS]</span></a>]` |[Toolbar](Toolbar-Template)|
| [DCF:TOOLBAR-CONTROLPANEL-ONCLICK] |Injects the UI code used to load the module [Control Panel](Control-Panel) page. Only rendered for portal administrators or superusers.  |`https://localhost/en-us/Forums/ctl/EDIT/mid/510`|  `[DCF:TOOLBAR-CONTROLPANEL-ONCLICK\|<a href="{0}"><i class="fa fa-bars fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:ControlPanel]</span></a>\]` |[Toolbar](Toolbar-Template)|
| [DCF:TOOLBAR-UNANSWERED-ONCLICK] |Injects the UI code used to load a page with topics marked as questions, but have not been marked as "resolved". | `https://localhost/en-us/Forums/afv/grid/afgt/unanswered`| `[DCF:TOOLBAR-UNANSWERED-ONCLICK\|<a href="{0}"><i class="fa fa-comment-o fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:Unanswered]</span></a>]` |[Toolbar](Toolbar-Template)|
| [DCF:TOOLBAR-UNRESOLVED-ONCLICK] |Injects the UI code used to load a page with topics marked as questions, but have not been marked as "resolved". |`https://localhost/en-us/Forums/afv/grid/afgt/unresolved` | `[DCF:TOOLBAR-UNRESOLVED-ONCLICK\|<a href="{0}"><i class="fa fa-question fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:Unresolved]</span></a>]` |[Toolbar](Toolbar-Template)|
| [DCF:TOOLBAR-ANNOUNCEMENTS-ONCLICK] |Injects the UI code used to load a page with topics marked as "announcements". | `https://localhost/en-us/Forums/afv/grid/afgt/announcements`| `[DCF:TOOLBAR-ANNOUNCEMENTS-ONCLICK|<a href="{0}"><i class="fa fa-bullhorn fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:Announcements]</span></a>]` |[Toolbar](Toolbar-Template)|
| [DCF:TOOLBAR-ACTIVETOPICS-ONCLICK] |Injects the UI code used to load a page with posts having most recent views. |`https://localhost/en-us/Forums/afv/grid/afgt/activetopics` | `[DCF:TOOLBAR-ACTIVETOPICS-ONCLICK\|<a href="{0}"><i class="fa fa-fire fa-fw fa-grey"></i><span class="dcf-link-text">[RESX:ActiveTopics]</span></a>]` |[Toolbar](Toolbar-Template)|
| [DCF:TOOLBAR-MOSTLIKED-ONCLICK] |Injects the UI code used to load a page with posts having most recent "likes".| `https://localhost/en-us/Forums/afv/grid/afgt/mostliked`|  `[DCF:TOOLBAR-MOSTLIKED-ONCLICK\|<a href="{0}"><i class="fa fa-thumbs-o-up fa-fw fa-grey"></i><span class="dcf-link-text">[RESX:MostLiked]</span></a>]`|[Toolbar](Toolbar-Template)|
| [DCF:TOOLBAR-MOSTREPLIES-ONCLICK] |Injects the UI code used to load a page with topics having most recent replies.|`https://localhost/en-us/Forums/afv/grid/afgt/mostreplies` |  `[DCF:TOOLBAR-MOSTREPLIES-ONCLICK\|<a href="{0}"><i class="fa fa-comments fa-fw fa-grey"></i><span class="dcf-link-text">[RESX:MostReplies]</span></a>]`|[Toolbar](Toolbar-Template)|
| [DCF:TOOLBAR-NOTREAD-ONCLICK] |Injects the UI code used to load a page with the user's unread posts. Not rendered for unauthenticated users.   |`https://localhost/en-us/Forums/afv/grid/afgt/notread` |`[DCF:TOOLBAR-NOTREAD-ONCLICK\|<a href="{0}"><i class="fa fa-eye-slash fa-fw fa-grey"></i><span class="dcf-link-text">[RESX:NotRead]</span></a>]`  |[Toolbar](Toolbar-Template)|
| [DCF:TOOLBAR-MYTOPICS-ONCLICK] |Injects the UI code used to load a page with the user's own posts. Not rendered for unauthenticated users.   |`https://localhost/en-us/Forums/afv/grid/afgt/mytopics` | `[DCF:TOOLBAR-MYTOPICS-ONCLICK\|<a href="{0}"><i class="fa fa-user fa-fw fa-grey"></i><span class="dcf-link-text">[RESX:MyTopics]</span></a>]`|[Toolbar](Toolbar-Template)|
| [DCF:TOOLBAR-MODERATE-ONCLICK] |Injects the UI code used to load the page for [moderating pending content](Moderation). Only rendered for portal administrators, superusers, or users assigned to a role with "Moderate" security.   |`https://localhost/en-us/Forums/afv/modtopics` |  `[DCF:TOOLBAR-MODERATE-ONCLICK\|<a href="{0}"><i class="fa fa-wrench fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:Moderate]</span></a>]` |[Toolbar](Toolbar-Template)|
| [DCF:TOOLBAR-MYSETTINGS-ONCLICK] |Injects the UI code used to load the page for managing a user's forum preferences. | `https://localhost/en-us/Forums/afv/grid/afgt/afprofile` | `[DCF:TOOLBAR-MYSETTINGS-ONCLICK\|<a href="{0}"><i class="fa fa-cog fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:MySettings]</span></a>]` |[Toolbar](Toolbar-Template)|
| [DCF:TOOLBAR-MYSUBSCRIPTIONS-ONCLICK] |Injects the UI code load the page for managing a user's subscriptions. Not rendered for unauthenticated users.  |`https://localhost/en-us/Forums/afv/grid/afgt/afsubscriptions` | `[DCF:TOOLBAR-MYSUBSCRIPTIONS-ONCLICK\|<a href="{0}"><i class="fa fa-envelope fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:MySubscriptions]</span></a>]` |[Toolbar](Toolbar-Template)|
| [DCF:TOOLBAR-MYSUBSCRIPTIONS-ONCLICK] |Injects the UI code load the page for managing a user's subscriptions. Not rendered for unauthenticated users.  |`https://localhost/en-us/Forums/afv/grid/afgt/afsubscriptions` | `[DCF:TOOLBAR-MYSUBSCRIPTIONS-ONCLICK\|<a href="{0}"><i class="fa fa-envelope fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:MySubscriptions]</span></a>]` |[Toolbar](Toolbar-Template)|
| [DCF:TOOLBAR-SEARCHURL] |Injects the link to load the module's search page.  | `https://localhost/en-us/Forums/afv/search`|  `[DCF:TOOLBAR-SEARCHURL\|<a class="dcf-search-option-advanced" href="{0}">[RESX:SearchAdvanced]</a>]`|[ToolbarSearchPopup](ToolbarSearchPopup-Template)|
| [DCF:TOOLBAR-SEARCHTEXT] |Injects the text resource [RESX:SearchAllForums]. | `Search All Forums`|  `[DCF:TOOLBAR-SEARCHTEXT\|<span class="dcf-search-link-text">{0}</span>]`|[ToolbarSearchPopup](ToolbarSearchPopup-Template)|

## Template Insertion Tokens 

|Token | Description | Used in Templates |
| -------------------------- | - | - |
|[DCF:TEMPLATE-POSTACTIONS] |Injects the "post actions" template.  | [TopicView](Topic-View-Template)|
|[DCF:TEMPLATE-TOPICACTIONS] |Injects the "topic actions" template.  | [TopicsView](Topics-View-Template)|
|[DCF:TEMPLATE-TOOLBAR] |Injects the "tool bar" template.  | Injected as part of module |
|[DCF:TEMPLATE-TOOLBARSEARCHPOPUP] |Injects the "tool bar search popup" template.  |[Toolbar](Toolbar-Template)|

## Template Section Tokens 

|Token | Description | Used in Templates |
| -------------------------- | - | - |
|[DCF:USERISAUTHENTICATED]...[/DCF:USERISAUTHENTICATED] |Shows content within token if user is authenticated.  | |
|[DCF:USERISNOTAUTHENTICATED]...[/DCF:USERISNOTAUTHENTICATED] |Shows content within token if user is not authenticated.  | |

## Utility Tokens 
|Token | Description | Template Example | Used in Templates |
| -------------------------- | - |- |-|
|[DCF:LOGINLINK] |Injects the DNN login URL   |[DCF:LOGINLINK\|`Please <a href="{0}">login</a> to join the conversation.]`||
|[DCF:LOGINPOPUPLINK] |Injects DNN login popup URL |[DCF:LOGINPOPULINK\|`Please <a href="[DCF:LOGINPOPUPLINK]" onclick="return '{0}';">login</a> to join the conversation\|Please <a href="[DCF:LOGINLINK]">login</a> to join the conversation.]`||
|[DCF:PORTALLOGOURL] |Injects the DNN portal's logo URL |`<img src="[DCF:PORTALLOGOURL]" style="max-width: 600px;" id="headerImage campaign-icon" width="200" />`|[SubscribedEmail](Email-Template)|
|[DCF:PORTALURLWITHOUTCULTURE] |Similar to `[PORTAL:URL]` BUT injects the DNN portal's URL but without culture (e.g. https://localhost/ rather than https://localhost/en-US/)   |||
|[ADDREPLY] |Renders a button used to add a reply. |   |[TopicsView](Topics-View-Template)|
|[ADDTOPIC] |Renders a button used to add a new topic. | |[TopicView](Topic-View-Template)|
|[AF:CONTROL:ADDFAVORITE] | Adds a button that will add the page to the browser favorites menu. |  |[ForumView](Forum-View-Template)|
|[AF:CONTROL:EMAIL] | A small envelope icon used for emailing posts. |  |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|
|[AF:CONTROL:PRINTER] | A small printer icon that links to a printer friendly display.|  |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|
|[BANNER] |Inserts a banner ad.  |  |[TopicView](Topic-View-Template)|
|[BREADCRUMB]|The breadcrumb style forum navigation bar.||[ForumView](Forum-View-Template)|
|[JUMPTO]|A small drop down list of the forums, allowing fast navigation.||[ForumView](Forum-View-Template), [TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|
|[MINISEARCH]|The small search box.||[TopicsView](Topics-View-Template)|
|[QUICKREPLY]|The quick reply form.||[TopicView](Topic-View-Template)|
|[WHOSONLINE]|A list of the currently online users.||[ForumView](Forum-View-Template)|

