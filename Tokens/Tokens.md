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
![Tokens Forum View2](../img/Tokens-ForumView2.png)

### TopicsView
![Tokens Topics View](../img/Tokens-TopicsView.png)

### TopicView
![Tokens Topic View2](../img/Tokens-TopicView2.png)

## Forum User ([FORUMUSER:\*])

Any standard DNN user token can be used: [PROFILE:\*], [USER:\*], [MEMBERSHIP:\*]

In addition, these user tokens are specific to DNN Community Forums:

|Token | Description | Sample Value | Template Example |
| -------------------------- | - | - |- |
| [FORUMUSER:AVATAR]|||
| [FORUMUSER:USERPROFILELINK]|||
| [FORUMUSER:USERCAPTION]|||
| [FORUMUSER:SIGNATURE]|||
| [FORUMUSER:DISPLAYNAME]|DNN user's display name for registered users. User-entered name for anonymous forum users, if feature enabled. | user1|
| [FORUMUSER:DATECREATED]|||
| [FORUMUSER:DATEUPDATED]|||
| [FORUMUSER:DATELASTPOST]|||
| [FORUMUSER:DATELASTREPLY]|||
| [FORUMUSER:DATELASTACTIVITY]|||
| [FORUMUSER:POSTCOUNT]|||
| [FORUMUSER:REPLYCOUNT]|||
| [FORUMUSER:TOPICCOUNT]|||
| [FORUMUSER:VIEWCOUNT]|||
| [FORUMUSER:ANSWERCOUNT]|||
| [FORUMUSER:REWARDPOINTS]|||
| [FORUMUSER:TOTALPOINTS]|||
| [FORUMUSER:RANKDISPLAY]|||
| [FORUMUSER:RANKNAME]|||
| [FORUMUSER:USERSTATUS]|||
| [FORUMUSER:USERSTATUSCSS]|||

## Forum Group ([FORUMGROUP:\*])
|Token | Description | Sample Value | Template Example |
| -------------------------- | - | - |- |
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

|Token | Description | Sample Value | Template Example |
| -------------------------- | - | - |- |
| [FORUM:FORUMID]      |||
| [FORUM:FORUMDESCRIPTION]|||   
| [FORUM:FORUMNAME]        |||   
| [FORUM:FORUMNAMENOLINK]        |||   
| [FORUM:FORUMGROUPID]   |||   
| [FORUM:FORUMICON]        |||
| [FORUM:FORUMICONCSS]   |||
| [FORUM:FORUMLINK]          |||   
| [FORUM:FORUMURL] (same as [FORUM:FORUMLINK]) |||   
| [FORUM:FORUMMAINLINK]        |||   
| [FORUM:GROUPLINK] (same as [FORUMGROUP:GROUPLINK]) | ||
| [FORUM:GROUPNAME] (same as [FORUMGROUP:NAME])|Inserts name of the forum group|Sample Forum Group|
| [FORUM:FORUMICON]|||
| [FORUM:FORUMICONCSS]|||
| [FORUM:FORUMGROUPNAME] (same as [FORUMGROUP:NAME])|Inserts name of the forum group|Sample Forum Group|
| [FORUM:FORUMGROUPLINK] (same as [FORUMGROUP:GROUPLINK]) |||
| [FORUM:LASTPOSTID]                      |||   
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
| [FORUM:STATUSCSSCLASS] |||   
| [FORUM:SUBSCRIBERCOUNT] |||   
| [FORUM:TOTALREPLIES]  |||   
| [FORUM:TOTALTOPICS]   |||   
| [FORUM:THEMELOCATION]|||

## Topic ([FORUMTOPIC:\*])
|Token | Description | Sample Value | Template Example |
| -------------------------- | - | - |- |
|[FORUMTOPIC:POSTID]  | | | |
|[FORUMTOPIC:TOPICID]  | | | |
|[FORUMTOPIC:CONTENTID]  | | | |
|[FORUMTOPIC:FORUMID]  | | | |
|[FORUMTOPIC:SUBJECT]  | | | |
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
|[FORUMTOPIC:LASTREPLYDISPLAYNAME]  | | | ||
|[FORUMTOPIC:DATECREATED]  | | | ||
|[FORUMTOPIC:DATEUPDATED]  | | | ||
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
|[FORUMTOPIC:LASTREPLYAUTHORID]  | | | ||
|[FORUMTOPIC:LASTREPLYAUTHORNAME]  | | | ||
|[FORUMTOPIC:LASTREPLYAUTHORDISPLAYNAME]  | | | ||
|[FORUMTOPIC:LASTREPLYAUTHORFIRSTNAME]  | | | ||
|[FORUMTOPIC:LASTREPLYAUTHORLASTNAME]  | | | ||
|[FORUMTOPIC:LASTREPLYAUTHOREMAIL]  | | | ||
|[FORUMTOPIC:LASTPOSTSUBJECT]  | | | ||
|[FORUMTOPIC:LASTPOSTAUTHORDISPLAYNAME]  | | | ||
|[FORUMTOPIC:LASTPOSTAUTHORDISPLAYNAMELINK]  | | | ||
|[FORUMTOPIC:STATUSCSSCLASS]  | | | ||
|[FORUMTOPIC:POSTICON]  | | | ||
|[FORUMTOPIC:POSTICONCSS]  | | | ||
|[FORUMTOPIC:ICONPINNED]  | | | ||
|[FORUMTOPIC:ICONUNPINNED]  | | | ||
|[FORUMTOPIC:ICONLOCKED]  | | | ||
|[FORUMTOPIC:ICONUNLOCKED]  | | | ||

## Topic Actions ([FORUMTOPIC:ACTIONxxxxONCLICK])

|Token | Description | Sample Value | Template Example |
| -------------------------- | - | - |- |
| [FORUMTOPIC:ACTIONEDITONCLICK] |  | | | 
| [FORUMTOPIC:ACTIONQUICKEDITONCLICK] |  | | | 
| [FORUMTOPIC:ACTIONREPLYONCLICK]|  | | | 
| [FORUMTOPIC:ACTIONQUOTEONCLICK]|  | | | 
| [FORUMTOPIC:ACTIONDELETEONCLICK]|  | | | 
| [FORUMTOPIC:ACTIONMOVEONCLICK]|  | | | 
| [FORUMTOPIC:ACTIONLOCKONCLICK]|  | | | 
| [FORUMTOPIC:ACTIONUNLOCKONCLICK]|  | | | 
| [FORUMTOPIC:ACTIONPINONCLICK]|  | | | 
| [FORUMTOPIC:ACTIONUNPINONCLICK]|  | | | 

## Post (topic and/or reply) ([FORUMPOST:\*])
|Token | Description | Sample Value | Template Example |
| -------------------------- | - | - |- |
|[FORUMPOST:POSTID]  | | | |
|[FORUMPOST:TOPICID]  | | | |
|[FORUMPOST:REPLYID]  | | | |
|[FORUMPOST:REPLYTOID]  | | | |
|[FORUMPOST:CONTENTID]  | | | |
|[FORUMPOST:SUBJECT]  | | | |
|[FORUMPOST:SUBJECT:nnn]  | | | |
|[FORUMPOST:SUMMARY]  | | | ||
|[FORUMPOST:SUMMARY:nnn]  | | | |
|[FORUMPOST:BODY]  | | | ||
|[FORUMPOST:BODY:nnn]  | | | ||
|[FORUMPOST:AUTHORID]  | | | ||
|[FORUMPOST:AUTHORNAME]  | | | ||
|[FORUMPOST:AUTHORDISPLAYNAME]  | | | ||
|[FORUMPOST:AUTHORFIRSTNAME]  | | | ||
|[FORUMPOST:AUTHORLASTNAME]  | | | ||
|[FORUMPOST:AUTHOREMAIL]  | | | ||
|[FORUMPOST:STATUSCSSCLASS]  | | | ||
|[FORUMPOST:POSTICON]  | | | ||
|[FORUMPOST:POSTICONCSS]  | | | ||
|[FORUMPOST:DATECREATED]  | | | ||
|[FORUMPOST:DATEUPDATED]  | | | ||
|[FORUMPOST:MODIPADDRESS]  | | | ||
|[FORUMPOST:MODEDITDATE]  | | | ||
|[FORUMPOST:EDITDATE]  | | | ||
|[FORUMPOST:SELECTEDANSWER]  | | | ||

## Post Actions (topic and/or reply) ([FORUMPOST:ACTIONxxxxONCLICK])
|Token | Description | Sample Value | Template Example |
| -------------------------- | - | - |- |
| [FORUMPOST:ACTIONEDITONCLICK] |  | | | 
| [FORUMPOST:ACTIONREPLYONCLICK]|  | | | 
| [FORUMPOST:ACTIONQUOTEONCLICK]|  | | | 
| [FORUMPOST:ACTIONDELETEONCLICK]|  | | | 
| [FORUMPOST:ACTIONMOVEONCLICK]|  | | | 
| [FORUMPOST:ACTIONLOCKONCLICK] (applies to topic thread [original topic and replies])|  | | | 
| [FORUMPOST:ACTIONUNLOCKONCLICK] (applies to topic thread [original topic and replies])|  | | | 
| [FORUMPOST:ACTIONPINONCLICK] (applies to topic thread [original topic and replies])|  | | | 
| [FORUMPOST:ACTIONUNPINONCLICK] (applies to topic thread [original topic and replies])|  | | | 
| [FORUMPOST:ACTIONBANONCLICK]|  | | | 
| [FORUMPOST:ACTIONALERTONCLICK]|  | | | 
| [FORUMPOST:ACTIONMARKANSWERONCLICK] (applies only to replies)|  | | |  