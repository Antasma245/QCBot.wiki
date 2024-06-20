Welcome to the QCBot *Commands Reference* wiki page! In this guide, you will learn what the different slash commands of QCBot do and how it looks like using them.

> [!NOTE]
> The different commands will be presented as follow: `/command-name [required-parameter] <optional-parameter>`

# Submissions-related commands

## `/submit [model-name] [technology] [extraction] [epochs] [link] [image] [demo] <note>`

Submit a voice model for validation to get a special role.

### Parameters

* `model-name` (string): The name of the voice model.
* `technology` (string): The technology used to train the model.
* `extraction` (string): The extraction method used to train the model.
* `epochs` (integer): The number of epochs the model has been trained for.
* `link` (string): The Huggingface link of the model.
* `image` (attachment): An image file that represents the model.
* `demo` (attachment): An audio file containing a demo of the model.
* `note` (string): A note.

### How it looks like

![submit](https://github.com/Antasma245/QCBot/assets/144015963/7acb410e-3d76-4173-97fa-86c04dd011b5)

## `/queue [submission-id]`

Check a submission's number in queue.

### Parameters

* `submission-id` (integer): The ID of a submission that's awaiting to be reviewed.

### How it looks like

![queue](https://github.com/Antasma245/QCBot/assets/144015963/5108a98e-2b22-4bd3-8d65-2d934389e7ca)

## `/cancel [submission-id]`

Cancel a submission.

### Parameters

* `submission-id` (integer): The ID of a submission that's awaiting to be reviewed.

### How it looks like

![cancel](https://github.com/Antasma245/QCBot/assets/144015963/9149c7ee-b7ad-447c-a5b9-c15570171b4f)

## `/check`

Review a submission.

### Parameters

None.

### How it looks like

![check](https://github.com/Antasma245/QCBot/assets/144015963/9bd2d3c3-fb74-43b7-b128-a8e6756b888d)

## `/checkplus`

Get a lit of all submissions in queue.

### Parameters

None.

### How it looks like

![checkplus](https://github.com/Antasma245/QCBot/assets/144015963/81d21fa4-b0d6-4532-9262-5610eacb5305)

## `/approve [submission-id] <comment>`

Approve a submission.

### Parameters

* `submission-id` (integer): The ID of a submission that's awaiting to be reviewed.
* `comment` (string): A comment.

### How it looks like

![approve](https://github.com/Antasma245/QCBot/assets/144015963/3ca9f99c-d524-4d10-9c6c-dd633278ce1d)

![approve2](https://github.com/Antasma245/QCBot/assets/144015963/03547772-a520-4901-ba91-e86a021c468c)

## `/reject [submission-id] [reason]`

Reject a submission.

### Parameters

* `submission-id` (integer): The ID of a submission that's awaiting to be reviewed.
* `reason` (string): A reason.

### How it looks like

![reject](https://github.com/Antasma245/QCBot/assets/144015963/11e3985b-af72-4c4d-9597-1349f76b7e0d)

![reject2](https://github.com/Antasma245/QCBot/assets/144015963/bec34340-6e26-4e82-a548-a62acf08de9d)

## `/role [action] [role] [target-user] [reason]`

Manage special roles.

### Parameters

* `action` (string): Whether to give or remove a role from a member.
* `role` (role): A role to give/remove from a member.
* `target-user` (user): The member to give/remove the role from.
* `reason` (string): A reason.

### How it looks like

![role](https://github.com/Antasma245/QCBot/assets/144015963/37b511c7-00f7-4430-94ce-9ddb447e3692)

![role2](https://github.com/Antasma245/QCBot/assets/144015963/6b34a8bd-2cde-40fa-a038-92d2d0903cdc)

## `/activity`

Check the different controller's activity.

### Parameters

None.

### How it looks like

![activity](https://github.com/Antasma245/QCBot/assets/144015963/1067a07a-3b9f-4b73-9727-d0d7fd2c7c88)

## `/cleardata [table]`

Clear a table.

### Parameters

* `table` (string): The table to clear.

### How it looks like

![cleardata](https://github.com/Antasma245/QCBot/assets/144015963/83f5d7dc-4c91-4c54-8309-73bd474a3491)

# MISC commands

## `/ping`

Check the bot's ping.

### Parameters

None.

### How it looks like

![ping](https://github.com/Antasma245/QCBot/assets/144015963/99598614-5b91-4532-aef8-0bcf6c1651cc)

## `/about`

Get general information about the bot.

### Parameters

None.

### How it looks like

![about](https://github.com/Antasma245/QCBot/assets/144015963/2c498eca-b957-4848-a780-12562eae033a)

## `/config <status> <activity-type> <activity-name> <nickname> <avatar>`

Customize the bot further.

### Parameters

* `status` (string): The bot's new status.
* `activity-type` (string): The type of the bot's new activity.
* `activity-name` (string): The name of the bot's new activity.
* `nickname` (string): The bot's new nickname.
* `avatar` (attachment): The bot's new avatar.

### How it looks like

![config](https://github.com/Antasma245/QCBot/assets/144015963/9c38fa2c-9629-47b6-b438-8ba50c77565a)

## `/say [text] <target-id> <ping-reply> <add-reaction> <edit>`

Make the bot say something.

### Parameters

* `text` (string): The text to send as the bot.
* `target-id` (string): The ID of a message.
* `ping-reply` (boolean): Whether to ping the target author.
* `add-reaction` (boolean): Whether to react to the target.
* `edit` (boolean): Whether to edit the target.

### How it looks like

![say](https://github.com/Antasma245/QCBot/assets/144015963/042db70e-7f27-4cca-a9f8-b41b1936f696)

> [!TIP]
> This command executes different actions depending on what parameters are present. For more information, see the chart below:
> ```mermaid
> graph TD;
> text-param(text) --> send-action[SEND] ------ send-explanation>Sends a message];
> text-param & target-id-param(target-id) & ping-reply-param(ping-reply) ---> reply-action[REPLY] ----- reply-explanation>Replies to the target message];
> text-param & target-id-param & add-reaction-param(add-reaction) ----> react-action[REACT] ---- react-explanation>Reacts to the target message];
> text-param & target-id-param & edit-param(edit) -----> edit-action[EDIT] --- edit-explanation>Edits the target message];
> ```

## `/apod`

Get the astronomy picture of the day.

### Parameters

None.

### How it looks like

![apod](https://github.com/Antasma245/QCBot/assets/144015963/fbde0040-3245-4ea8-8b79-51b927191092)
Image copyright owner: Carlos Taylor