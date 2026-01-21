New in 09.02.00, badges are a way to reward forum users for their participation.
<img width="713" height="541" alt="image" src="https://github.com/user-attachments/assets/abdbb9f4-5ea7-4636-a995-2a29df625ec5" />

Once awarded, badges remain with the user forever. Badges can be manually removed by an administrator. Note however, that this is really only effective for a manually awarded badge (an automatically-awarded badge will just be re-awarded in the future).

## Control Panel

Badges are managed in the Control Panel:

<img width="962" height="273" alt="image" src="https://github.com/user-attachments/assets/cd6830b0-edf5-4eff-9fde-fd00b50f1b86" />

### Badge Options

<img width="598" height="643" alt="image" src="https://github.com/user-attachments/assets/4e112494-d153-4898-bbd0-db001a6522a0" />

* _Badge_ - name of the badge
* _Description_ - will display as a popup tooltip over the badge; used to describe the badge and how it is awarded
* _Sort Order_ - badges with higher numbers are display more prominently in the user's profile
* _Metric_ - how a badge award is determined (see below)
* _Threshold_ - combined with the metric to determine how badge is award (see below)
* _Markup_ - what HTML markup to display and/or with Image
* _Image_ - what badge image to display (images are stored in `DNNCommunityForums/badges` under portal root)
* _Send user a notification when awarded_ - will send a DNN notification to the user when badge is awarded
* _Don't send an older user a notification when backfilling awards_ - prevents sending badge award notifications to existing users when first awarding badges after an upgrade

## Scheduled job

Badges that are based on metrics are awarded automatically using a scheduled job that runs (by default) daily.

<img width="684" height="815" alt="image" src="https://github.com/user-attachments/assets/b0567636-855b-4a47-b4c6-8a5986a76bcb" />


## Badge Images

Badge images are stored in the `DNNCommunity/Badges` folder in the Portal root:

<img width="360" height="163" alt="image" src="https://github.com/user-attachments/assets/be3045af-3df1-4f8f-a9ab-1e7360096397" />

## Metrics

Badges are set up with a rule of a "metric" and a "threshold". Once the threshold is met for the given metric, the badge is awarded.

The following metrics are available:
* None - badge is to be manually awarded
* New Member - user created in past 30 days
* Topics Created
* Replies Created
* Likes Received
* Topics Read

## Default Badges

To get started, new installations and upgrades of DNN Community Forums will be configured with these badges:

* _New Member_ - awarded to a new user
* _New Poster_ - awarded upon first topic posted
* _Engaged Poster_ - awarded to a user who has posted 10 topics during a 30-day interval
* _Avid Poster_ - awarded to a user posting 20 topics during a 90-day interval
* _Helpful Replier_ - awarded to a user who replies 5 times during a 30-day interval
* _Most Liked_ - awarded to a user whose posts are 'liked' 20 times during a 90 day interval
* _Engaged Reader_ - awarded to a user who reads 10 topics during a 30-day interval
* _Avid Reader_ - awarded to a user who reads 60 topics during a 90-day interval 
* _MVP_ - awarded manually by the administrator
* _Lifesaver_ - awarded manually by the administrator
* _Dedicated User_ - awarded manually by the administrator

## Tokens / Templates

New tokens added with \[BADGE:*\] prefix :
See [user badge tokens](TokenReference#user-badge-badge)