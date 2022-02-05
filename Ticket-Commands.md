## The following section covers the list and examples of commands used for ticket management.

**Note: These commands can only be executed in the ticket channel and nowhere outside tickets.**
***

## add
Adds a user to the ticket.

`*add <@user>`

### Example:

`*add @DeadSpark`

`*add 792035244165300224`

## remove
Remove a user from the ticket.

`*remove <@user>`

### Example:

`*remove @DeadSpark`

`*remove 792035244165300224`

## close 
Automatically transcript and close the ticket. Will send the transcript in logs.

`*close [reason]`

### Example:

`*close` _(close without a reason)_

`*close sticky ticket` _(Close with reason "sticky ticket")_

## rename
Rename the ticket channel name to the new name supplied as a String parameter.

`*rename <new name>`

### Example:

`*rename funny` _(we change the name of the ticket to funny)_
