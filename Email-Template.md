# Tokens in Subject Line and Body

The subject line and body can be tailored using a template and token substitutions. 
A subscriber can either be a "forum subscriber" (if subscribed to a particular forum but not to a given topic) or a "topic subscriber" (if subscribed to a given topic). 

## Email Tokens
(Here are new tokens added in 07.00.05 and 07.00.07 to craft more meaningful subject lines)

`[NEWPOST]` inserts text "new post" if not a reply

`[NEWREPLY]` inserts text "new reply" if a reply

`[POSTEDTO]` inserts text "posted to" if not a reply

`[REPLIEDTO]` inserts text "replied to" if a reply

`[POSTEDORREPLIEDTO]` will insert "replied to" if a reply or "posted" if not a reply

`[SUBSCRIBEDTOPIC]` "Subscribed Topic"

`[SUBSCRIBEDTOPICSUBJECT]` "Subscribed Topic {subject}"

`[SUBSCRIBEDTOPICFORUMNAME]` "Subscribed Topic {subject} on Forum {forumname}"

`[SUBSCRIBEDFORUM]` "Subscribed Forum"

`[SUBSCRIBEDFORUMNAME]` "Subscribed Forum {forumname}"

`[SUBSCRIBEDFORUMORTOPICSUBJECTFORUMNAME]` "Topic {subject} on Subscribed Forum {forumname}" (if a forum subscriber) or "Subscribed Topic {subject} on Forum {forumname}" (if a topic subscriber)

## Default Email subject for new installations:
`[DISPLAYNAME]` `[POSTEDORREPLIEDTO]` `[SUBSCRIBEDFORUMORTOPICSUBJECTFORUMNAME]` on `[PORTALNAME]`

## Sample subject lines

1. `A [NEWPOST][NEWREPLY] has been added to [FORUMNAME]` results in:
 `A new post has been added to Sample Forum 2`

2. `A [NEWPOST][NEWREPLY] has been added to [SUBSCRIBEDTOPICFORUMNAME][SUBSCRIBEDFORUMNAME] on [PORTALNAME]` results in:

a. `A new reply has been added to Subscribed Forum Sample Forum 2 on My Website` _[for a forum subscriber]_

b. `A new reply to Subscribed Topic RE: I need help on Forum Questions and Answers on My Website` _[for a topic subscriber]_


3. `[DISPLAYNAME] [POSTEDTO][REPLIEDTO] [SUBSCRIBEDTOPICFORUMNAME][SUBSCRIBEDFORUMNAME] on [PORTALNAME]` results in:

a. `John User posted to Forum Questions and Answers on My Website`_[for a forum subscriber]_

b. `John User replied to Subscribed Topic RE: I need help on Forum Questions and Answers on My Website`_[for a topic subscriber]_


4. `[DISPLAYNAME] [POSTEDORREPLIEDTO] [SUBSCRIBEDFORUMORTOPICSUBJECTFORUMNAME] on [PORTALNAME]` results in:

a. `John User posted I need help on Subscribed Forum Questions and Answers on My Website`_[a new post for a forum subscriber]_

b. `John User replied to Subscribed Topic RE: I need help on Forum Questions and Answers on My Website`_[for a topic subscriber]_


## Email Tokens

|Token|Description|Applies To|
|-|-|-|
|[[BODY]([BODY)]|Inserts the body of a post.|[Email Template](Email-Template)|
|[[COMMENTS]([COMMENTS)]|For moderation emails, the reason for the not approving the post.| [Email Template](Email-Template)|
|[[DISPLAYNAME]([DISPLAYNAME)]|The display name of the users.|[Forum View Template](Forum-View-Template), [Email Template](Email-Template)|
|[[FIRSTNAME]([FIRSTNAME)]|The first name of the users.|[Email Template](Email-Template)|
|[[FORUMLINK]([FORUMLINK)]|The hyperlink to the forum. For a text URL, use [[FORUMURL]([FORUMURL)]|[Topic View Template](Topic-View-Template), [Topics View Template](Topics-View-Template), [Email Template](Email-Template)| 
|[[FORUMNAME]([FORUMNAME)]|The name of the forum.|[Forum View Template](Forum-View-Template), [Topic View Template](Topic-View-Template), [Topics View Template](Topics-View-Template), [Email Template](Email-Template)|
|[[FORUMURL]([FORUMURL)]|The link to the forum as text. For a hyperlink to the forum, use [[FORUMLINK]([FORUMLINK)].|[Email Template](Email-Template)|
|[[FULLNAME]([FULLNAME)]|The full name of the users.| [Email Template](Email-Template)|
|[[GROUPNAME]([GROUPNAME)]|The name of a forum group.|[Forum View Template](Forum-View-Template), [Topic View Template](Topic-View-Template), [Topics View Template](Topics-View-Template), [Email Template](Email-Template)|
|[[HYPERLINK]([HYPERLINK)]|A hyperlink to the topic. Same as [[LINK]([LINK)]|[Email Template](Email-Template)|
|[[LASTNAME]([LASTNAME)]|The last name of the users.| [Email Template](Email-Template)|
|[[LINK]([LINK)]|A hyperlink to the topic. Same as [[HYPERLINK]([HYPERLINK)]. For URL as text, use [[LINKURL]([LINKURL)]|[Email Template](Email-Template)|
|[[LINKURL]([LINKURL)]|The URL for the topic as text. For hyperlink, use [[LINK]([LINK)] |[Email Template](Email-Template)|
|[[NEWPOST]([NEWPOST)]|If a new posting (not a reply), inserts 'a new post'. For replies, use [[NEWREPLY]([NEWREPLY)]. For either, use [[NEWPOST]([NEWPOST)][[NEWREPLY]([NEWREPLY)] and the correct one will be substituted. |[Email Template](Email-Template)|
|[[NEWREPLY]([NEWREPLY)]|If a reply, inserts 'a new reply'. For new posts, use [[NEWPOST]([NEWPOST)]. For either, use [[NEWPOST]([NEWPOST)][[NEWREPLY]([NEWREPLY)] and the correct one will be substituted. (New in 07.00.05)|[Email Template](Email-Template)|
|[[POSTDATE]([POSTDATE)]|The date of the post.|[Topic View Template](Topic-View-Template), [Email Template](Email-Template)||
|[[POSTEDTO]([POSTEDTO)]|If a new posting (not a reply), inserts 'posted to'. For replies, use [[REPLIEDTO]([REPLIEDTO)]. For either, use [[POSTEDTO]([POSTEDTO)][[REPLIEDTO]([REPLIEDTO)] and the correct one will be substituted. (New in 07.00.05)|[Email Template](Email-Template)|
|[[POSTEDORREPLIEDTO]([POSTEDORREPLIEDTO)]|If a new posting (not a reply), inserts 'posted'; for a reply, inserts 'replied to'. (New in 07.00.07)|[Email Template](Email-Template)|
|[[REPLIEDTO]([REPLIEDTO)]|If a reply, inserts 'replied to'. For new posts, use [[POSTEDTO]([POSTEDTO)]. For either, use [[POSTEDTO]([POSTEDTO)][[REPLIEDTO]([REPLIEDTO)] and the correct one will be substituted.  (New in 07.00.05)|[Email Template](Email-Template)|
|[[SUBSCRIBEDFORUM]([SUBSCRIBEDFORUM)]|Inserts the words 'Subscribed Forum'. (New in 07.00.05) |[Email Template](Email-Template)|
|[[SUBSCRIBEDFORUMNAME]([SUBSCRIBEDFORUMNAME)]|Inserts 'Subscribed Forum {forumname}'. (New in 07.00.05) |[Email Template](Email-Template)|
|[[SUBSCRIBEDFORUMORTOPICSUBJECTFORUMNAME]([SUBSCRIBEDFORUMORTOPICSUBJECTFORUMNAME)]|"Topic {subject} on Subscribed Forum {forumname}" (if a forum subscriber) or "Subscribed Topic {subject} on Forum {forumname}" (if a topic subscriber). (New in 07.00.07)|[Email Template](Email-Template)|
|[[SUBSCRIBEDTOPIC]([SUBSCRIBEDTOPIC)]|Inserts the words 'Subscribed Topic'. (New in 07.00.05)|[Email Template](Email-Template)|
|[[SUBSCRIBEDTOPICSUBJECT]([SUBSCRIBEDTOPICSUBJECT)]|Inserts 'Subscribed Topic {subject}'. (New in 07.00.05)|[Email Template](Email-Template)|
|[[SUBSCRIBEDTOPICFORUMNAME]([SUBSCRIBEDTOPICFORUMNAME)]|Inserts 'Subscribed Topic {subject} on Forum {forumname}'. (New in 07.00.05)|[Email Template](Email-Template)|
|[[SUBJECT]([SUBJECT)]|The subject of the topic.|[Topic View Template](Topic-View-Template), [Topics View Template](Topics-View-Template), [Email Template](Email-Template)|
|[[USERID]([USERID)]|The user’s id number.|[Forum View Template](Forum-View-Template), [Topic View Template](Topic-View-Template), [Email Template](Email-Template)|
|[[USERNAME]([USERNAME)]|The username.|[Topic View Template](Topic-View-Template), [Email Template](Email-Template)|