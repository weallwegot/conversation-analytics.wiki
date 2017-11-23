## What Is a Text Equivalent? (An important detail to understand in this project)
# Text Equivalent: 
a series of consecutive texts that have occurred within a short time frame of each other from the same sender; for this analysis the time frame for blocking is 90 seconds. These objects have a representative timestamp associated with them which is calculating by averaging all of the constituent text timestamps. The implementation can be found here: [TextEquivalent.py](https://github.com/weAllWeGot/conversation-analytics/blob/master/src/convo_objects/TextEquivalent.py)

------------------------------------------------------------------------------------------------------------------
## Calculation Definitions

the majority of the implementations for the following definitions can be found here:
[metric_calculation.py](https://github.com/weAllWeGot/conversation-analytics/blob/master/src/calc_engine/metric_calculations.py) 

TL;DR: 
this project makes extensive use of the `datetime` library for measuring elapsed times between Text Equivalents and regular expressions for the detection of specific occurrences in a given Text Equivalent.
------------------------------------------------------------------------------------------------------------------


# Response Rate: 
Measured as a median response rates to a given participants messages in seconds. The suffix on the variable name tells you the relevant participant. Thus `response_rate_me` says how long 'Me' will wait before receiving a text message reply from the other person.

# Double Text Rate: 
The percentage of messages that you send that are double texts. Defined as sending a text and not receiving a response for longer than the time frame for blocking (defined in Text Equivalent). The plan is for this threshold to be configurable in the analysis.

# Emoji Rate: 
The percentage of Text Equivalents from a conversation participant sent that contain an emoji in them.


regex:


`ur'(\ud838[\udc50-\udfff])|([\ud839-\ud83d][\udc00-\udfff])|(\ud83e[\udc00-\udfbf])|([\udc50-\udfff]\ud838)|([\udc00-\udfff][\ud839-\ud83d])|([\udc00-\udfbf]\ud83e)'`

# Top 10 Emojis: 
The top 10 most used emojis (repeats in one Text Equivalent don't count more than once) from a conversation participant. These are listed as their common names as defined by [Official Unicode CLDR Names](http://unicode.org/emoji/charts/full-emoji-list.html)

# Longest Drought:
 The longest amount of days that pass without an exchange between participants.

# Longest Streak:
 Number of consecutive days with text messages exchanged between participants.

# Average Length:
 The average length of Text Equivalents from a conversation participant sent measured by the number of words.

# Laugh Rate:
 The percentage of Text Equivalents sent from a conversation participant that contain some form of laughter.
 
regex:

 `r'\b(a*ha+h[ha]*|o?l+o+l+[ol]*|lma[o]+)\b'`

# Curse Rate:
 The percentage of Text Equivalents from a conversation participant sent that contain some form of cursing.
 
regex:

 `r'\b([s]+[h]+[i]+[t]+|[f]+[u]+[c]+[k]+|[b]+[i]+[t]+[c]+[h]+)\b'`

# Link Rate:
 The percentage of Text Equivalents from a conversation participant sent that contain a link in them.
 
regex:

 `r'http[s]?://(?:[a-zA-Z]|[0-9]|[$-_@.&+]|[!*\(\),]|(?:%[0-9a-fA-F][0-9a-fA-F]))+'`

