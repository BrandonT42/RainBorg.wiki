# Operator List

1. BasedVico
2. RockSteady
3. Ereptor
4. Bebop
5. SoreGums
6. Zpalmtree
7. Nnamon

# Operational Commands
| Command | Usage | Description |
| --- | --- | --- |
| $pause | $pause | Pauses the tip cycle from running |
| $resume | $resume | Resumes the tip cycle if it is paused |
| $adduser | $adduser @BasedVico @Ereptor | Adds a user to the user pool in the current channel. You may add multiple users using this command. |
| $removeuser | $removeuser @BasedVico @Ereptor | Removes a user from the user pool in the current channel. You may remove multiple users using this command. |
| $reset | $reset | Empties all current user pools and clears the greylist. |
| $dotip | $dotip | Manually spends the current tip cycle if there is an eligible channel. |

# Setup Commands
| Command | Usage | Description |
| --- | --- | --- |
| $addchannel | $addchannel #general 5 | Adds a new tip-able channel with the specified randomization weight. Weight must be over 0. |
| $removechannel | $removechannel #general | Removes a tip-able channel. |
| $addstatuschannel | $addstatuschannel #raindance | Adds a new status message channel, this is the channel the bot shows its "tut tut" messages on. |
| $removestatuschannel | $removestatuschannel #raindance | Removes a status message channel. |
| $addoperator | $addoperator @Menks | Adds a new bot operator. You may add multiple users using this command. |
| $removeoperator | $removeoperator @Menks | Removes a bot operator. |

Note that the above commands also accept channel or user IDs accordingly.

# Value Commands
| Command | Usage | Description |
| --- | --- | --- |
| $tipmin | $tipmin 10 |  |
| $tipmax | $tipmax 100 |  |
| $usermin | $usermin 3 |  |
| $usermax | $usermax 5 |  |
| $waitmin | $waitmin 30000 |  |
| $waitmax | Waitmax 60000 |  |

# Informational
| Command | Usage | Description |
| --- | --- | --- |
| $info | $info takes no parameters |  |
| $blacklist | $blacklist takes no parameters |  |
| $userpools | $userpools takes no parameters |  |
| $channels | $channels takes no parameters |  |
| $operators | $operators takes no parameters |  |

# Moderation
| Command | Usage | Description |
| --- | --- | --- |
| $warn | $warn @User1 @User2 |  |
| $exile | $exile @User1 @User2 |  |
| $unexile | $unexile @User1 @User2 |  |