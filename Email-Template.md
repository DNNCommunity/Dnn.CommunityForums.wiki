# Subject Line

The subject line can be tailored using a template and token substitutions. 
A subscriber can either be a "forum subscriber" (if subscribed to a particular forum but not to a given topic) or a "topic subscriber" (if subscribed to a given topic). 

## Email Subject Tokens


[[DISPLAYNAME]([DISPLAYNAME)] The display name of the user / author who posted

[[NEWPOST]([NEWPOST)]
`[NEWPOST]` inserts text "new post" if not a reply
`[NEWREPLY]` inserts text "new reply" if a reply

`[POSTEDTO]` inserts text "posted to" if not a reply
`[REPLIEDTO]` inserts text "replied to" if a reply

`[SUBSCRIBEDTOPIC]` "Subscribed Topic"
`[SUBSCRIBEDTOPICSUBJECT]` "Subscribed Topic {subject}"
`[SUBSCRIBEDTOPICFORUMNAME]` "Subscribed Topic {subject} on Forum {forumname}"
`[SUBSCRIBEDFORUM]` "Subscribed Forum"
`[SUBSCRIBEDFORUMNAME]` "Subscribed Forum {forumname}"

## Default Email subject for new installations:
`[DISPLAYNAME]` `[POSTEDTO]``[REPLIEDTO]` `[SUBSCRIBEDTOPICFORUMNAME]``[SUBSCRIBEDFORUMNAME]` on `[PORTALNAME]`

## Sample subject lines

1. `A [NEWPOST][NEWREPLY] has been added to [FORUMNAME]`
2. `A [NEWPOST][NEWREPLY] has been added to [SUBSCRIBEDTOPICFORUMNAME][SUBSCRIBEDFORUMNAME] on [PORTALNAME]`
3. `[DISPLAYNAME] [POSTEDTO][REPLIEDTO] [SUBSCRIBEDTOPICFORUMNAME][SUBSCRIBEDFORUMNAME] on [PORTALNAME]`
results in:

a. `A new post has been added to Sample Forum 2`
b. `A new reply has been added to Subscribed Forum Sample Forum 2 on My Website` _[for a forum subscriber]_
c. `A new reply to Subscribed Topic RE: I need help on Forum Questions and Answers on My Website` _[for a topic subscriber]_
d. `John User posted to Forum Questions and Answers on My Website`_[for a forum subscriber]_
e. `John User replied to Subscribed Topic RE: I need help on Forum Questions and Answers on My Website`_[for a topic subscriber]_
