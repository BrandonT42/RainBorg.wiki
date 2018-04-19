# Description

Here will be a list of all operator-only commands that the RainBorg accepts, as well as a list of current operators.

# Operator List

1. BasedVico
2. RockSteady
3. Ereptor
4. Bebop
5. SoreGums
6. Zpalmtree
7. Nnamon

# Operational Commands
| Command | Description | Usage |
| --- | --- | --- |
| $pause | Pauses the tip cycle from running | $pause takes no parameters |
| $resume | Resumes the tip cycle if it is paused | $resume takes no parameters |
| $adduser | Adds a user to the user pool in the current channel. You may add multiple users using this command. | $adduser @BasedVico @Ereptor |
| $removeuser | Removes a user from the user pool in the current channel. You may remove multiple users using this command. | $removeuser @BasedVico @Ereptor |
| $reset | Empties all current user pools and clears the greylist. | $reset takes no parameters |
| $dotip | Manually spends the current tip cycle if there is an eligible channel. | $dotip takes no parameters |

# Setup Commands
| Command | Description | Usage |
| --- | --- | --- |
| $addchannel | Adds a new tip-able channel with the specified randomization weight. Weight must be over 0. | $addchannel #general 5 |
| $removechannel | Removes a tip-able channel. | $removechannel #general |
| $addstatuschannel | Adds a new status message channel, this is the channel the bot shows its "tut tut" messages on. | $addstatuschannel #raindance |
| $removestatuschannel | Removes a status message channel. | $removestatuschannel #raindance |
| $addoperator | Adds a new bot operator. You may add multiple users using this command. | $addoperator @Menks |
| $removeoperator | Removes a bot operator. | $removeoperator @Menks |

Note that the above commands also accept channel or user IDs accordingly.

# Value Commands

$tipmin

$tipmax

$usermin

$usermax

$waitmin

$waitmax

Information:

$info

$blacklist

$userpools

$channels

$operators

Moderation:

$warn

$exile

$unexile