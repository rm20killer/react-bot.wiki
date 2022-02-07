# WORK IN PROGRESS / NOT READY FOR USE

## The following section covers commands and examples for moderation

## ban (Mod only)
the ban command takes 3 arguments, the user, a reason, and a special function. It will dm the user if you don't say not to dm them

`*ban [@user] <reason> <function>`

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


## unban (Mod only)
the unban command takes 2 arguments, the user, and a reason

`*unban [@user] <reason>`

### examples:

`*unabn 144567396835917824 not sure why riz was banned so unabanning` _(just bans)_

## kick
the kick command takes 2 arguments, the user, and a reason

`*kick [@user] <reason> <function>`

### Functions:
-a
> anonymous, does not dm the user that they have been banned


### examples:

`*kick 159985870458322944 being a bad bot` 

`*kick 312244116719140867 -a` _(kick but does not dm)_

## warn
warn a user

`*warn [@user] <reason> <function>`

### Functions:
-a
> anonymous, does not dm the user that they have been banned

### examples:

`*warn  774604852754907156 random reason`

`*warn  774604852754907156 random reason -a` _(Does not dm them)_

## infractions
get last 10 warn and total number of warns

`*infractions [@user] <warn ID>`


### examples:

`*infractions 774604852754907156`

`*infractions 774604852754907156 0` _(get oldest warn)_

## clear
mass deletes messages. Max deletion is 100 per command but if you input a user it will only search 100 messages and from those 100 messages will only delete messages sent by that user. It will also supply a transcript (transcript don't show images yet)

`*clear [amount] <@user>`

### examples:

`*clear 99` _(delete 99 messages)_

`*clear 100 774604852754907156` _(checks 100 messages and than delete message if it been sent by that user)_

## clearinfractions (mod only)

`*clearinfractions [@user] [warnId || -a]`

### examples:

`*clearinfractions 774604852754907156 0` _(removes oldest warning)_

`*clearinfractions 774604852754907156 -a` _(removes all warnings)_
