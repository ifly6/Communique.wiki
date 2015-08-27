# Starting with Communiqué

Note that to run Communiqué, you will need Java 8 or above.

![](https://cloud.githubusercontent.com/assets/984052/9506637/4fd0c980-4c17-11e5-9aa6-74daefef4160.png)

First, we need to familiarise ourselves with the tab interface. There are three tabs:

* **Log** – This pane tells you what Communiqué is doing. If there is a bug, _please_ send us a copy of your log. It would be extremely helpful.
* **Code** – This pane is where you list the recipients to which Communiqué will send telegrams. We will talk about the Communiqué syntax later.
* **Recipients** – This pane is where Communiqué tells you what it believes you told it. Most of the time, it will be correct. If there is something wrong, report it to us using the Issues feature. Also, it will give you an estimate on how long your telegram should take (quite helpful).

Second, there are a few buttons and buttons on the bottom of the screen. They are vital to Communiqué's operation. There are six:

* **Key Boxes** – The first three are the boxes in which you put your Client key, Secret key, and Telegram ID (in that order). 
* **Recruitment Setting** – Also, there is a checkbox which specifies the relevant telegram-rate for your telegrams (either 180 seconds if checked or 30 seconds if not checked). 
* **Execution** – There are two more buttons, 'Parse' and 'Send'. Parse will parse the Communiqué Code for you and tell you what Communiqué thinks. Send will... send.

Third, on the top, there are three menus. There are again, three:

* **File** – This menu deals with file manipulation (something quite helpful when seeking integration with Marconi)
* **Commands** – This menu deals with helping you deal with information more readily, providing ways to import keys, recipients, and prowling into the internal functions of Communiqué.
* **Help** – This menu does not really do anything except tell you about Communiqué.

# Communiqué's Recipient Syntax

Communiqué allows you to specify your recipients in four ways:

1. Naturally, there is the standard method of simply just spelling the nation out. There is no syntax for this.
2. Then, there is a way of negating a nation from the entire list. If negated, it will not show up in the results, even if another specification puts it there. Do this by using the `/`.
3. This helps with the issue of specifying certain parts of a group. For example, if I ask for all WA delegates, then I would put in the tag `WA:delegates`. Or, if I wanted all the people in a region, I would write `region:europe` (or whatever region you're looking at).
4. Lastly, and probably most powerfully, you can specify overlapping groups. Thus, if I want _only_ the WA members in a region, then I would say `WA:members->region:europe` or, if I need the delegate of a region, `WA:delegates->region:europe`.

So, if I want to send a telegram to myself; but not the nation of Cambigta; all members of the Rejected Realms who are in the World Assembly, except their Delegate; and everyone in the region of Nordic Council, I would write:

    imperium_anglorum
    /cambigta
    wa:members->region:the rejected realms
    /wa:delegates->region:the rejected realms
    region->nordic council

# Save Scumming with Communiqué

Communiqué is built to track your recipients and prevent any such accusations of spamming if multiple telegrams are accidentally sent to the same recipient for the same purpose.

When your sending-run ends, Communiqué will automatically update your Code pane using the negation symbol to show that certain nations were already sent to. Then, you can save this using the save dialogue and reload it later if you want to continue your campaign.

So, if I complete a campaign for lets say, the Housecat Memorandum, I will have an updated code pane which shows:

    wa:delegates
    .... all Delegates who received the TG, prefixed with a '/' ....

(along with the saved client key, secret key, and telegram ID). Now, if you want to run the campaign on a headless server, that is easy: [[use Marconi|using Marconi]]. Further edits can be done to the code pane to take actions necessary.