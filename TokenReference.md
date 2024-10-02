# Tokens


You can inject values using standard DNN tokens using the following prefixes:
- [USER:\*]
- [PROFILE:\*]
- [MEMBERSHIP:\*]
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

|Token | Description | Sample Value | Template Example | Used in Templates |
| -------------------------- | - | - |- |- |
| [FORUMUSER:AVATAR]|||
| [FORUMUSER:USERPROFILELINK]|||
| [FORUMUSER:USERCAPTION]|The caption for a user.||
| [FORUMUSER:SIGNATURE]|The user’s signature.|||[TopicView](Topic-View-Template)|
| [FORUMUSER:DISPLAYNAME]|DNN user's display name for registered users. User-entered name for anonymous forum users, if feature enabled. | user1|
| [FORUMUSER:DATECREATED]|||
| [FORUMUSER:DATEUPDATED]|||
| [FORUMUSER:DATELASTPOST]|||
| [FORUMUSER:DATELASTREPLY]|||
| [FORUMUSER:DATELASTACTIVITY]|||
| [FORUMUSER:POSTCOUNT]|The total number of topics and replies created by a user.||
| [FORUMUSER:REPLYCOUNT]|The total number of replies created by a user.||
| [FORUMUSER:TOPICCOUNT]|The total number of topics created by a user.||
| [FORUMUSER:VIEWCOUNT]|||
| [FORUMUSER:ANSWERCOUNT]|||
| [FORUMUSER:REWARDPOINTS]|||
| [FORUMUSER:TOTALPOINTS]|||
| [FORUMUSER:RANKDISPLAY]|Displays the picture representing a user’s rank.|||[TopicView](Topic-View-Template)|
| [FORUMUSER:RANKNAME]|The name of a users rank.|||[TopicView](Topic-View-Template)|
| [FORUMUSER:USERSTATUS]|Shows if a user is online or offline.|||[TopicView](Topic-View-Template)|
| [FORUMUSER:USERSTATUSCSS]|||

## Forum Group ([FORUMGROUP:\*])
|Token | Description | Sample Value | Template Example | Used in Templates |
| -------------------------- | - | - | - |- |
| [FORUMGROUP:GROUPID] |Inserts database key for forum group. Use with bootstrap or JavaScript as a target.| 2 |`<a class="bs-collapse" data-toggle="collapse" href="#forum-group-[FORUMGROUP:FORUMGROUPID]" role="button" data-bs-toggle="collapse"> `
| [FORUMGROUP:FORUMGROUPID] (same as [FORUMGROUP:GROUPID]) |Inserts database key for forum group. Use with bootstrap or JavaScript as a target.| 2 |`<a class="bs-collapse" data-toggle="collapse" href="#forum-group-[FORUMGROUP:FORUMGROUPID]" role="button" data-bs-toggle="collapse"> `
| [FORUMGROUP:GROUPLINK] | ||
| [FORUMGROUP:FORUMGROUPLINK] (same as [FORUMGROUP:GROUPLINK]) |||
| [FORUMGROUP:NAME]|Inserts name of the forum group|Sample Forum Group|
| [FORUMGROUP:GROUPNAME] (same as [FORUMGROUP:NAME])|Inserts name of the forum group|Sample Forum Group|
| [FORUMGROUP:FORUMGROUPNAME] (same as [FORUMGROUP:NAME])|Inserts name of the forum group|Sample Forum Group|
| [FORUMGROUP:GROUPCOLLAPSE]|||
| [FORUMGROUP:THEMELOCATION]|||


## Forum ([FORUM:\*])

|Token | Description | Sample Value | Template Example | Used in Templates |
| -------------------------- | - | - |- | - |
| [FORUM:FORUMID]      ||1||
| [FORUM:FORUMDESCRIPTION]|The description of each forum.|Forum for discussing something.|   |   [ForumView](Forum-View-Template), [TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template)|
| [FORUM:FORUMNAME]        |The name of the forum.|||   [ForumView](Forum-View-Template), [TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template)|
| [FORUM:FORUMNAMENOLINK] (same as [FORUM:FORUMNAME]) |The name of the forum.|||   [ForumView](Forum-View-Template), [TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template)|
| [FORUM:FORUMGROUPID]   |||   
| [FORUM:FORUMLINK]          |The hyperlink to the forum. ||   |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template)|
| [FORUM:FORUMURL] (same as [FORUM:FORUMLINK]) |The hyperlink to the forum. ||   |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template)|
| [FORUM:FORUMMAINLINK]        |The link to the main forum view.|| |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|  
| [FORUM:GROUPLINK] (same as [FORUMGROUP:GROUPLINK]) | The link to the forum group.|||[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|
| [FORUM:GROUPNAME] (same as [FORUMGROUP:NAME])|Inserts name of the forum group|Sample Forum Group|
| [FORUM:FORUMICON]|Inserts an icon showing status of the forum  (indicates read entries).|||[ForumView](Forum-View-Template)|
| [FORUM:FORUMICONCSS]|FontAwesome icon showing status of the forum (indicates read entries).|||[ForumView](Forum-View-Template)|
| [FORUM:FORUMGROUPNAME] (same as [FORUMGROUP:NAME])|Inserts name of the forum group|Sample Forum Group|
| [FORUM:FORUMGROUPLINK] (same as [FORUMGROUP:GROUPLINK]) |||
| [FORUM:LASTPOSTID]                      |The id of the latest post||   |
| [FORUM:LASTPOSTDATE]                      |||   
| [FORUM:LASTPOSTSUBJECT]             |||   
| [FORUM:LASTPOSTSUBJECT:nnn]   |||   
| [FORUM:LASTPOSTUSERID]                      |||   
| [FORUM:LASTPOSTUSERNAME]                      |||  
| [FORUM:LASTPOSTFIRSTNAME]                      |||   
| [FORUM:LASTPOSTLASTNAME]                      |||    
| [FORUM:LASTPOSTDISPLAYNAME]                      |||  
| [FORUM:LASTPOSTAUTHORDISPLAYNAME] (same as [FORUM:LASTPOSTAUTHORDISPLAYNAMELINK])|||  
| [FORUM:LASTPOSTAUTHORDISPLAYNAMELINK] |||   
| [FORUM:MODLINK]         |||   
| [FORUM:PARENTFORUMID]   |||   
| [FORUM:PARENTFORUMLINK] |||   
| [FORUM:PARENTFORUMNAME] |||   
| [FORUM:RSSLINK]         |||   
| [FORUM:SOCIALGROUPID]   |||   
| [FORUM:STATUSCSSCLASS] |CSS class indicating status of a forum. See [Status-CSS-Class-Token](Status-CSS-Class-Token) || |
| [FORUM:SUBSCRIBERCOUNT] |Shows number of subscribers to a forum (new in 07.00.10)|||  [ForumView](Forum-View-Template), [TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|
| [FORUM:TOTALREPLIES]  |The total number of replies in a forum.||   |[ForumView](Forum-View-Template)|
| [FORUM:TOTALTOPICS]   |The total number of topics in a forum.||   |[ForumView](Forum-View-Template)|
| [FORUM:THEMELOCATION]|||

## Topic ([FORUMTOPIC:\*])
|Token | Description | Sample Value | Template Example | Used in Templates |
| -------------------------- | - | - |- |-|
|[FORUMTOPIC:POSTID]  | | | |
|[FORUMTOPIC:TOPICID]  | | | |
|[FORUMTOPIC:CONTENTID]  | | | |
|[FORUMTOPIC:FORUMID]  | | | |
|[FORUMTOPIC:SUBJECT]  | | | |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template),[QuickReply](Quick-Reply-Template) (New in 08.00.00)|
|[FORUMTOPIC:SUBJECTLINK]  | | | |
|[FORUMTOPIC:LASTREADURL]  | | | |
|[FORUMTOPIC:LASTREPLYURL]  | | | |
|[FORUMTOPIC:BODYTITLE]  | | | |
|[FORUMTOPIC:SUMMARY]  | | | ||
|[FORUMTOPIC:SUMMARY:NNN]  | | | |
|[FORUMTOPIC:BODY]  | | | ||
|[FORUMTOPIC:BODY:NNN]  | | | ||
|[FORUMTOPIC:LASTREPLYID]  | | | ||
|[FORUMTOPIC:REPLYCOUNT]  | | | ||
|[FORUMTOPIC:VIEWCOUNT]  | | | ||
|[FORUMTOPIC:SUBSCRIBERCOUNT]  | | | ||
|[FORUMTOPIC:STATUS]  | | | ||
|[FORUMTOPIC:STATUSID]  | | | ||
|[FORUMTOPIC:PREVIOUSTOPIC]  | | | ||
|[FORUMTOPIC:PREVIOUSTOPICLINK]  | | | ||
|[FORUMTOPIC:NEXTTOPIC]  | | | ||
|[FORUMTOPIC:NEXTTOPICLINK]  | | | ||
|[FORUMTOPIC:RATING]  | | | ||
|[FORUMTOPIC:TOPICURL]  | | | ||
|[FORUMTOPIC:FORUMURL]  | | | ||
|[FORUMTOPIC:LINK]  | | | ||
|[FORUMTOPIC:URL]  | | | ||
|[FORUMTOPIC:DATECREATED]  |The date the topic was created. | ||[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|
|[FORUMTOPIC:DATEUPDATED] |The date the topic was updated. | | |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|
|[FORUMTOPIC:MODIPADDRESS]  | | | ||
|[FORUMTOPIC:MODEDITDATE]  | | | ||
|[FORUMTOPIC:LASTPOSTDATE]  | | | ||
|[FORUMTOPIC:EDITDATE]  | | | ||
|[FORUMTOPIC:AUTHORID]  | | | ||
|[FORUMTOPIC:AUTHORNAME]  | | | ||
|[FORUMTOPIC:AUTHORDISPLAYNAME]  | | | ||
|[FORUMTOPIC:AUTHORDISPLAYNAMELINK]  | | | ||
|[FORUMTOPIC:AUTHORFIRSTNAME]  | | | ||
|[FORUMTOPIC:AUTHORLASTNAME]  | | | ||
|[FORUMTOPIC:AUTHOREMAIL]  | | | ||
|[FORUMTOPIC:LASTREPLYAUTHORID]  | | | 
|[FORUMTOPIC:LASTREPLYAUTHORNAME]  | | | 
|[FORUMTOPIC:LASTREPLYAUTHORDISPLAYNAME]  | | | 
|[FORUMTOPIC:LASTREPLYDISPLAYNAME]  | | | 
|[FORUMTOPIC:LASTREPLYAUTHORFIRSTNAME]  | | | 
|[FORUMTOPIC:LASTREPLYAUTHORLASTNAME]  | | | 
|[FORUMTOPIC:LASTREPLYAUTHOREMAIL]  | | | 
|[FORUMTOPIC:LASTPOSTSUBJECT]  | | | |[TopicsView](Topics-View-Template)|
|[FORUMTOPIC:LASTPOSTSUBJECT:nnn]  | | | |[TopicsView](Topics-View-Template)|
|[FORUMTOPIC:LASTPOSTAUTHORDISPLAYNAME]  | The user who made the last post.| | |[TopicsView](Topics-View-Template)|
|[FORUMTOPIC:LASTPOSTAUTHORDISPLAYNAMELINK]  |The user who made the last post | | |[TopicsView](Topics-View-Template)|
|[FORUMTOPIC:STATUSCSSCLASS]  | CSS class indicating status of a topic. See [Status-CSS-Class-Token](Status-CSS-Class-Token)| | |
|[FORUMTOPIC:POSTICON]  |The icon a user chooses for their topic.  |||[TopicsView](Topics-View-Template)|
|[FORUMTOPIC:POSTICONCSS]  | | | 
|[FORUMTOPIC:ICONPINNED]  | | | 
|[FORUMTOPIC:ICONUNPINNED]  | | | 
|[FORUMTOPIC:ICONLOCKED]  | | | 
|[FORUMTOPIC:ICONUNLOCKED]  | | | 

## Topic Actions ([FORUMTOPIC:ACTIONxxxxONCLICK])
Note: All of these tokens render a UI element, and apply the DNN Community Forums security. For example, even if you have [FORUMTOPIC:ACTIONDELETEONCLICK] in a template, the delete UI element is only rendered when the user viewing the page as the appropriate security access to delete.

|Token | Description | Sample Value | Template Example | Used in Templates |
| -------------------------- | - | - |- |-|
| [FORUMTOPIC:ACTIONEDITONCLICK] | Injects the UI code used to edit a topic.  | |`[FORUMTOPIC:ACTIONEDITONCLICK|<a href="{0}" title="[RESX:EditTopic]"><i class="fa fa-pencil-square-o fa-fw fa-blue"></i></a>]`| [TopicActions](TopicActions)|
| [FORUMTOPIC:ACTIONQUICKEDITONCLICK] | Injects the UI code used to set various topic options.| |`[FORUMTOPIC:ACTIONQUICKEDITONCLICK|<a href="javascript:void(0)" title="[RESX:TopicQuickEdit]" onclick="{0}"><i class="fa fa-cog fa-fw fa-blue"></i></a>]` |  [TopicActions](TopicActions)|
| [FORUMTOPIC:ACTIONREPLYONCLICK]| Injects the UI code used to reply to a topic.  | | |  [TopicActions](TopicActions)|
| [FORUMTOPIC:ACTIONQUOTEONCLICK]|  Injects the UI code used to quote from a topic when creating a reply.| | |  [TopicActions](TopicActions)|
| [FORUMTOPIC:ACTIONDELETEONCLICK]|  Injects the UI code used to delete a topic and its replies. | |`[FORUMTOPIC:ACTIONDELETEONCLICK|<a href="javascript:void(0)" onclick="{0}" style="vertical-align: middle;" title="[RESX:DeleteTopic]"><i class="fa fa-trash-o fa-fw fa-blue"></i></a>]` |  [TopicActions](TopicActions)|
| [FORUMTOPIC:ACTIONMOVEONCLICK] (applies to topic thread [original topic and replies])|  Injects the UI code used to move a topic thread.  | |`[FORUMTOPIC:ACTIONMOVEONCLICK|<a href="javascript:void(0)" onclick="{0}" title="[RESX:MoveTopic]" style="vertical-align: middle;"><i class="fa fa-exchange fa-rotate-90 fa-blue"></i></a>]`|  [TopicActions](TopicActions)|
| [FORUMTOPIC:ACTIONLOCKONCLICK] (applies to topic thread [original topic and replies])|  Injects the UI code used to lock a topic. | |`[FORUMTOPIC:ACTIONLOCKONCLICK|<a href="javascript:void(0)" class="dcf-topic-lock-outer" onclick="{0}" title="[RESX:LockTopic]" style="vertical-align: middle;"><i class="fa fa-lock fa-fw fa-blue dcf-topic-lock-inner"></i></a>]`|  [TopicActions](TopicActions)|
| [FORUMTOPIC:ACTIONUNLOCKONCLICK] (applies to topic thread [original topic and replies])|  Injects the UI code used to unlock a topic.|  |`[FORUMTOPIC:ACTIONUNLOCKONCLICK|<a href="javascript:void(0)" class="dcf-topic-lock-outer" onclick="{0}" title="[RESX:UnLockTopic]" style="vertical-align: middle;"><i class="fa fa-unlock fa-fw fa-blue dcf-topic-lock-inner"></i></a>]` |  [TopicActions](TopicActions)|
| [FORUMTOPIC:ACTIONPINONCLICK] (applies to topic thread [original topic and replies])| Injects the UI code used to pin a topic. | | `[FORUMTOPIC:ACTIONPINONCLICK|<a href="javascript:void(0)" class="dcf-topic-pin-outer" onclick="{0}" title="[RESX:PinTopic]" style="vertical-align: middle;"><i class="fa fa-thumb-tack fa-fw fa-blue dcf-topic-pin-pin dcf-topic-pin-inner"></i></a>]`|  [TopicActions](TopicActions)|
| [FORUMTOPIC:ACTIONUNPINONCLICK]  (applies to topic thread [original topic and replies])| Injects the UI code used to unpin a topic.|| `[FORUMTOPIC:ACTIONUNPINONCLICK|<a href="javascript:void(0)" class="dcf-topic-pin-outer" onclick="{0}" title="[RESX:UnPinTopic]" style="vertical-align: middle;"><i class="fa fa-thumb-tack fa-fw fa-blue dcf-topic-pin-pin dcf-topic-pin-inner"></i></a>]`|  [TopicActions](TopicActions)|

## Post (topic and/or reply) ([FORUMPOST:\*])
|Token | Description | Sample Value | Template Example | Used in Templates |
| -------------------------- | - | - |- | -|
|[FORUMPOST:POSTID]  |The id of the individual post. | | |[TopicView](Topic-View-Template)|
|[FORUMPOST:TOPICID]  |The id of the originating topic. | | |
|[FORUMPOST:REPLYID] (only applies to replies) | The id of the originating topic.| | |
|[FORUMPOST:REPLYTOID]  | Not currently used | | |
|[FORUMPOST:CONTENTID]  | | | |
|[FORUMPOST:SUBJECT]  | | | |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template),[QuickReply](Quick-Reply-Template) (New in 08.00.00)|
|[FORUMPOST:SUBJECT:nnn]  | | | |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template),[QuickReply](Quick-Reply-Template) (New in 08.00.00)|
|[FORUMPOST:SUMMARY]  | | | ||
|[FORUMPOST:SUMMARY:nnn]  | | | |
|[FORUMPOST:BODY]  | Inserts the body of a post.| | |[SubscribedEmail](Email-Template),[QuickReply](Quick-Reply-Template)|
|[FORUMPOST:BODY:nnn]  |Inserts the body of a post. Use nnn (digits) for first nnn characters.  | ||[SubscribedEmail](Email-Template),[QuickReply](Quick-Reply-Template)|
|[FORUMPOST:AUTHORID]  | The database key of the author of the post or reply.| | ||
|[FORUMPOST:AUTHORNAME]  | The database key of the author of the post or reply.| | ||
|[FORUMPOST:AUTHORDISPLAYNAME]  |The display name of the author of the post or reply. | | ||
|[FORUMPOST:AUTHORFIRSTNAME]  | The first name of the author of the post or reply.| | ||
|[FORUMPOST:AUTHORLASTNAME]  | The last name of the author of the post or reply.| | ||
|[FORUMPOST:AUTHOREMAIL]  | The email of the author of the post or reply.| | ||
|[FORUMPOST:STATUSCSSCLASS]  | CSS class indicating status of a topic or reply. See [Status-CSS-Class-Token](Status-CSS-Class-Token)| | ||
|[FORUMPOST:POSTICON]  | | | ||
|[FORUMPOST:POSTICONCSS]  | | | ||
|[FORUMPOST:DATECREATED]  |The date the topic was created. | ||[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|
|[FORUMPOST:DATEUPDATED] |The date the topic was updated. | ||[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|
|[FORUMPOST:MODIPADDRESS]  |The IP address of the user. Only visible by moderators. || |[TopicView](Topic-View-Template)|
|[FORUMPOST:MODEDITDATE]  | | | ||
|[FORUMPOST:EDITDATE]  | | | ||
|[FORUMPOST:SELECTEDANSWER]  | | | ||

## Post Actions (topic and/or reply) ([FORUMPOST:ACTIONxxxxONCLICK])
Note: All of these tokens render a UI element, and apply the DNN Community Forums security. For example, even if you have [FORUMPOST:ACTIONDELETEONCLICK] in a template, the delete UI element is only rendered when the user viewing the page as the appropriate security access to delete.

|Token | Description | Sample Value | Template Example | Used in Templates |
| -------------------------- | - | - |- |-|
| [FORUMPOST:ACTIONEDITONCLICK] |  Injects the UI code used to edit a post. | |`[FORUMPOST:ACTIONEDITONCLICK|<li onclick="window.location.href='{0}';" title="[RESX:Edit]"><i class="fa fa-pencil fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:Edit]</span></li>]`|  [PostActions](PostActions)|
| [FORUMPOST:ACTIONREPLYONCLICK]|  Injects the UI code used to reply to a post. | | `[FORUMPOST:ACTIONREPLYONCLICK|<li onclick="window.location.href='{0}';" title="[RESX:Reply]"><i class="fa fa-reply fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:Reply]</span></li>]`|  [PostActions](PostActions)|
| [FORUMPOST:ACTIONQUOTEONCLICK]|  Injects the UI code used to quote from a post when creating a reply. | |`[FORUMPOST:ACTIONQUOTEONCICK|<li onclick="window.location.href='{0}';" title="[RESX:Quote]"><i class="fa fa-quote-left fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:Quote]</span></li>]` |  [PostActions](PostActions)|
| [FORUMPOST:ACTIONDELETEONCLICK]| Injects the UI code used to delete a post. | |`[FORUMPOST:ACTIONDELETEONCLICK|<li onclick="{0}" title="[RESX:Delete]"><i class="fa fa-trash-o fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:Delete]</span></li>]` |  [PostActions](PostActions)|
| [FORUMPOST:ACTIONMOVEONCLICK] (applies to topic thread [original topic and replies])|  Injects the UI code used to move a topic thread. | |`[FORUMPOST:ACTIONMOVEONCLICK|<li onclick="{0}" title="[RESX:Move]"><i class="fa fa-exchange fa-rotate-90 fa-blue"></i><span class="dcf-link-text">[RESX:Move]</span></li>]` |  [PostActions](PostActions)|
| [FORUMPOST:ACTIONLOCKONCLICK] (applies to topic thread [original topic and replies])|  Injects the UI code used to lock a topic.| |`[FORUMPOST:ACTIONLOCKONCLICK|<li onclick="{0}" title="[RESX:LockTopic]" class="dcf-topic-lock-outer"><i class="fa fa-lock fa-fm fa-blue dcf-topic-lock-inner"></i><span class="dcf-topic-lock-text dcf-link-text">[RESX:Lock]</span></li>]` |  [PostActions](PostActions)|
| [FORUMPOST:ACTIONUNLOCKONCLICK] (applies to topic thread [original topic and replies])|  Injects the UI code used to unlock a topic.  | | `[FORUMPOST:ACTIONUNLOCKONCLICK|<li onclick="{0}" title="[RESX:UnLockTopic]" class="dcf-topic-lock-outer"><i class="fa fa-unlock fa-fm fa-blue dcf-topic-lock-inner"></i><span class="dcf-topic-lock-text dcf-link-text">[RESX:UnLock]</span></li>]`|  [PostActions](PostActions)|
| [FORUMPOST:ACTIONPINONCLICK] (applies to topic thread [original topic and replies])| Injects the UI code used to pin a topic. | |`[FORUMPOST:ACTIONPINONCLICK|<li onclick="{0}" title="[RESX:PinTopic]" class="dcf-topic-pin-outer"><i class="fa fa-thumb-tack fa-fm fa-blue dcf-topic-pin-unpin dcf-topic-pin-inner"></i><span class="dcf-topic-pin-text dcf-link-text">[RESX:Pin]</span></li>]` |  [PostActions](PostActions)|
| [FORUMPOST:ACTIONUNPINONCLICK] (applies to topic thread [original topic and replies])| Injects the UI code used to unpin a topic. | | `[FORUMPOST:ACTIONUNPINONCLICK|<li onclick="{0}" title="[RESX:UnPinTopic]" class="dcf-topic-pin-outer"><i class="fa fa-thumb-tack fa-fm fa-blue dcf-topic-pin-unpin dcf-topic-pin-inner"></i><span class="dcf-topic-pin-text dcf-link-text">[RESX:UnPin]</span></li>]`|  [PostActions](PostActions)|
| [FORUMPOST:ACTIONBANONCLICK]|  Injects the UI code used to remove offensive posts and unauthorize the author's DNN account. | | `[FORUMPOST:ACTIONBANONCLICK|<li onclick="window.location.href='{0}';" title="[RESX:Ban]"><i class="fa fa-ban fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:Ban]</span></li>]`|  [PostActions](PostActions)|
| [FORUMPOST:ACTIONALERTONCLICK]|  Injects the UI code for users to press to report a post.| |`[FORUMPOST:ACTIONALERTONCLICK|<li onclick="window.location.href='{0}';" title="[RESX:Alert]"><i class="fa fa-bell-o fa-fw fa-blue"></i><span class="dcf-link-text">[RESX:Alert]</span></li>]` |  [PostActions](PostActions)|
| [FORUMPOST:ACTIONMARKANSWERONCLICK] (applies only to replies)| Injects the UI code that users press to answer the topic's question. | |`[FORUMPOST:ACTIONMARKANSWERONCLICK|<li onclick="{0}" title="[RESX:Status:SelectAnswer]" class="af-markanswer">[RESX:Status:SelectAnswer]</li>]` |   [PostActions](PostActions)|



## Email Notification Tokens 
|Token | Description | Sample Value | Template Example | Used in Templates |
| -------------------------- | - | - |- |-|
|[NEWPOST] |If a new posting (not a reply), inserts 'a new post'. For replies, use [NEWREPLY]. For either, use [NEWPOST][NEWREPLY] and the correct one will be substituted. (New in 07.00.05) | |  |[SubscribedEmail](Email-Template)|
|[NEWREPLY] |If a reply, inserts 'a new reply'. For new posts, use [NEWPOST]. For either, use [NEWPOST][NEWREPLY] and the correct one will be substituted. (New in 07.00.05) | |  |[SubscribedEmail](Email-Template)|
|[POSTEDTO] |If a new posting (not a reply), inserts 'posted to'. For replies, use [REPLIEDTO]. For either, use [POSTEDTO][REPLIEDTO] and the correct one will be substituted. (New in 07.00.05) | |  |[SubscribedEmail](Email-Template)|
|[POSTEDORREPLIEDTO] |If a new posting (not a reply), inserts 'posted'; for a reply, inserts 'replied to'. (New in 07.00.07)| |  |[SubscribedEmail](Email-Template)|
|[REPLIEDTO] |If a reply, inserts 'replied to'. For new posts, use [POSTEDTO]. For either, use [POSTEDTO][REPLIEDTO] and the correct one will be substituted. (New in 07.00.05) | |  |[SubscribedEmail](Email-Template)|
|[SUBSCRIBEDFORUM]|Inserts the words 'Subscribed Forum'. (New in 07.00.05) | |  |[SubscribedEmail](Email-Template)|
|[SUBSCRIBEDFORUMNAME]|Inserts 'Subscribed Forum `{forumname}`'. (New in 07.00.05)  | |  |[SubscribedEmail](Email-Template)|
|[SUBSCRIBEDFORUMORTOPICSUBJECTFORUMNAME]|"Topic `{subject}` on Subscribed Forum `{forumname}`" (if a forum subscriber) or "Subscribed Topic `{subject}` on Forum `{forumname}`" (if a topic subscriber). (New in 07.00.07) | |  |[SubscribedEmail](Email-Template)|
|[SUBSCRIBEDTOPIC]|Inserts the words 'Subscribed Topic'. (New in 07.00.05) | |  |[SubscribedEmail](Email-Template)|
|[SUBSCRIBEDTOPICSUBJECT]|Inserts 'Subscribed Topic `{subject}`'. (New in 07.00.05)  | |  |[SubscribedEmail](Email-Template)|
|[SUBSCRIBEDTOPICFORUMNAME]|Inserts 'Subscribed Topic `{subject}` on Forum `{forumname}`'. (New in 07.00.05)  | |  |[SubscribedEmail](Email-Template)|

## Utility Tokens 
|Token | Description | Sample Value | Template Example | Used in Templates |
| -------------------------- | - | - |- |-|
| [ADDREPLY] |Renders a button used to add a reply. | |  |[TopicsView](Topics-View-Template)|
| [ADDTOPIC] |Renders a button used to add a new topic. | |  |[TopicView](Topic-View-Template)|
| [AF:CONTROL:ADDFAVORITE] | Adds a button that will add the page to the browser favorites menu.| |  |[ForumView](Forum-View-Template)|
| [AF:CONTROL:EMAIL] | A small envelope icon used for emailing posts.| |  |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|
| [AF:CONTROL:PRINTER] | A small printer icon that links to a printer friendly display.| |  |[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|
|[BANNER] |Inserts a banner ad.  | |  |[TopicView](Topic-View-Template)|
|[BREADCRUMB]|The breadcrumb style forum navigation bar.|||[ForumView](Forum-View-Template)|
|[JUMPTO]|A small drop down list of the forums, allowing fast navigation.|||[ForumView](Forum-View-Template), [TopicView](Topic-View-Template), [TopicsView](Topics-View-Template)|
|[MINISEARCH]|The small search box.|||[TopicsView](Topics-View-Template)|
|[QUICKREPLY]|The quick reply form.|||[TopicView](Topic-View-Template)|
|[WHOSONLINE]|A list of the currently online users.|||[ForumView](Forum-View-Template)|
