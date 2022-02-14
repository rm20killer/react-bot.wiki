# WORK IN PROGRESS / NOT READY FOR USE

## The following section covers commands and examples for moderation

## `*ban <@user> [time] [reason] [function]` (Mod only)
the ban command takes 3 arguments, the user, a reason, and a special function. It will dm the user if you don't say not to dm them

### Time

<number><timeframe>

s - secounds

m - minutes

h - Hours

d - days

### Functions:
-a
> anonymous, does not dm the user that they have been banned

-c 
>clear, will search 100 messages in the chat you banning in, it will delete any messages that are sent by that user and save them in a transcript which will be sent in the log channel with the ban log.

### examples:

`*ban 792035244165300224 being mean -ac` _(ban but not dm and clear messages)_

`*ban 312244116719140867 being too cool -a` _(ban but does not dm)_

`*ban 227490301688676354 admin abuse -c` _(ban and clear messages)_

`*ban 159985870458322944 supporting NFTs` _(bans and dm the user)_


***

## `*unban <@user> [reason]` (Mod only)
the unban command takes 2 arguments, the user, and a reason

### examples:

`*unabn 144567396835917824 not sure why riz was banned so unabanning` _(just unbans)_


***

## `*kick <@user> [reason] [function]`
the kick command takes 2 arguments, the user, and a reason

### Functions:
-a
> anonymous, does not dm the user that they have been banned


### examples:

`*kick 159985870458322944 being a bad bot` 

`*kick 312244116719140867 -a` _(kick but does not dm)_


***

## `*warn <@user> [reason] [function]`
warn a user

### Functions:
-a
> anonymous, does not dm the user that they have been banned

### examples:

`*warn  774604852754907156 random reason`

`*warn  774604852754907156 random reason -a` _(Does not dm them)_


***

## `*infractions <@user> [warn ID]`
get last 10 warn and total number of warns

### examples:

`*infractions 774604852754907156`

`*infractions 774604852754907156 0` _(get oldest warn)_


***

## `*mute <@user> [time] [reason]`
Mutes a user

### Time

<number><timeframe>

s - secounds

m - minutes

h - Hours

d - days

### Examples:

`*mute 774604852754907156 1h reason` _(mutes for 1 hour for "reason")_

`*mute 774604852754907156 1d reason` _(mutes for 1 day for "reason")_

`*mute 774604852754907156 reason` _(perm muetes for "reason")_

## `*clear <amount> [@user]`
mass deletes messages. Max deletion is 100 per command but if you input a user it will only search 100 messages and from those 100 messages will only delete messages sent by that user. It will also supply a transcript (transcript don't show images yet)

### examples:

`*clear 99` _(delete 99 messages)_

`*clear 100 774604852754907156` _(checks 100 messages and then delete message if it been sent by that user)_


***

## `*clearinfractions <@user> <warnId || function>` (mod only)
clear warnings

### Functions:
-a
> all, removes all warnings

### examples:

`*clearinfractions 774604852754907156 0` _(removes oldest warning)_

`*clearinfractions 774604852754907156 -a` _(removes all warnings)_
