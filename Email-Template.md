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
|[[BODY]]([BODY])|Inserts the body of a post.|[SubscribedEmail](Email-Template)|
|[[COMMENTS]]([COMMENTS])|For moderation emails, the reason for the not approving the post.| [SubscribedEmail](Email-Template)|
|[[DISPLAYNAME]]([DISPLAYNAME])|The display name of the users.|[ForumView](Forum-View-Template), [SubscribedEmail](Email-Template)|
|[[FIRSTNAME]]([FIRSTNAME])|The first name of the users.|[SubscribedEmail](Email-Template)|
|[[FORUMLINK]]([FORUMLINK])|The hyperlink to the forum. For a text URL, use [[FORUMURL]]([FORUMURL)]|[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template)| 
|[[FORUMNAME]]([FORUMNAME])|The name of the forum.|[ForumView](Forum-View-Template), [TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template)|
|[[FORUMURL]]([FORUMURL])|The link to the forum as text. For a hyperlink to the forum, use [[FORUMLINK]]([FORUMLINK)].|[SubscribedEmail](Email-Template)|
|[[FULLNAME]]([FULLNAME])|The full name of the users.| [SubscribedEmail](Email-Template)|
|[[GROUPNAME]]([GROUPNAME])|The name of a forum group.|[ForumView](Forum-View-Template), [TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template)|
|[[HYPERLINK]]([HYPERLINK])|A hyperlink to the topic. Same as [[LINK]]([LINK)]|[SubscribedEmail](Email-Template)|
|[[LASTNAME]]([LASTNAME])|The last name of the users.| [SubscribedEmail](Email-Template)|
|[[LINK]]([LINK])|A hyperlink to the topic. Same as [[HYPERLINK]]([HYPERLINK)]. For URL as text, use [[LINKURL]]([LINKURL)]|[SubscribedEmail](Email-Template)|
|[[LINKURL]]([LINKURL])|The URL for the topic as text. For hyperlink, use [[LINK]]([LINK)] |[SubscribedEmail](Email-Template)|
|[[NEWPOST]]([NEWPOST])|If a new posting (not a reply), inserts 'a new post'. For replies, use [[NEWREPLY]]([NEWREPLY)]. For either, use [[NEWPOST]]([NEWPOST)][[NEWREPLY]]([NEWREPLY)] and the correct one will be substituted. |[SubscribedEmail](Email-Template)|
|[[NEWREPLY]]([NEWREPLY])|If a reply, inserts 'a new reply'. For new posts, use [[NEWPOST]]([NEWPOST)]. For either, use [[NEWPOST]]([NEWPOST)][[NEWREPLY]]([NEWREPLY)] and the correct one will be substituted. (New in 07.00.05)|[SubscribedEmail](Email-Template)|
|[[POSTDATE]]([POSTDATE])|The date of the post.|[TopicView](Topic-View-Template), [SubscribedEmail](Email-Template)||
|[[POSTEDTO]]([POSTEDTO])|If a new posting (not a reply), inserts 'posted to'. For replies, use [[REPLIEDTO]]([REPLIEDTO)]. For either, use [[POSTEDTO]]([POSTEDTO)][[REPLIEDTO]]([REPLIEDTO)] and the correct one will be substituted. (New in 07.00.05)|[SubscribedEmail](Email-Template)|
|[[POSTEDORREPLIEDTO]]([POSTEDORREPLIEDTO])|If a new posting (not a reply), inserts 'posted'; for a reply, inserts 'replied to'. (New in 07.00.07)|[SubscribedEmail](Email-Template)|
|[[REPLIEDTO]]([REPLIEDTO])|If a reply, inserts 'replied to'. For new posts, use [[POSTEDTO]]([POSTEDTO)]. For either, use [[POSTEDTO]]([POSTEDTO)][[REPLIEDTO]]([REPLIEDTO)] and the correct one will be substituted.  (New in 07.00.05)|[SubscribedEmail](Email-Template)|
|[[SUBSCRIBEDFORUM]]([SUBSCRIBEDFORUM])|Inserts the words 'Subscribed Forum'. (New in 07.00.05) |[SubscribedEmail](Email-Template)|
|[[SUBSCRIBEDFORUMNAME]]([SUBSCRIBEDFORUMNAME])|Inserts 'Subscribed Forum {forumname}'. (New in 07.00.05) |[SubscribedEmail](Email-Template)|
|[[SUBSCRIBEDFORUMORTOPICSUBJECTFORUMNAME]]([SUBSCRIBEDFORUMORTOPICSUBJECTFORUMNAME)]|"Topic {subject} on Subscribed Forum {forumname}" (if a forum subscriber) or "Subscribed Topic {subject} on Forum {forumname}" (if a topic subscriber). (New in 07.00.07)|[SubscribedEmail](Email-Template)|
|[[SUBSCRIBEDTOPIC]]([SUBSCRIBEDTOPIC])|Inserts the words 'Subscribed Topic'. (New in 07.00.05)|[SubscribedEmail](Email-Template)|
|[[SUBSCRIBEDTOPICSUBJECT]]([SUBSCRIBEDTOPICSUBJECT])|Inserts 'Subscribed Topic {subject}'. (New in 07.00.05)|[SubscribedEmail](Email-Template)|
|[[SUBSCRIBEDTOPICFORUMNAME]]([SUBSCRIBEDTOPICFORUMNAME])|Inserts 'Subscribed Topic {subject} on Forum {forumname}'. (New in 07.00.05)|[SubscribedEmail](Email-Template)|
|[[SUBJECT]]([SUBJECT])|The subject of the topic.|[TopicView](Topic-View-Template), [TopicsView](Topics-View-Template), [SubscribedEmail](Email-Template)|
|[[USERID]]([USERID])|The user’s id number.|[ForumView](Forum-View-Template), [TopicView](Topic-View-Template), [SubscribedEmail](Email-Template)|
|[[USERNAME]]([USERNAME])|The username.|[TopicView](Topic-View-Template), [SubscribedEmail](Email-Template)|