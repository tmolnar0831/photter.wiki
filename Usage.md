# Available commands

The following commands should be typed into the common chat window, or in private message to the bot.

## .weather

This is the main command of the bot. It accepts a single city like

`.weather barcelona`

Or a city name followed by a country like

`.weather madrid, spain`

It is possible to use state or province name after the city as well like

`.weather millinocket, maine`

It is also possible to use multi word city names.

`.weather smiths falls, ontario`

Calling the command without any parameter will trigger the bot to look up the location data in its lightweight database for the invoking nickname if it previously set the location data with `.setlocation`.

`.weather`

### .setlocation

Setting the location for a nickname means that the `.weather` command will look up the saved location from a database instead of from its parameters.

Running this command again will **update** the location setting.

`.setlocation budapest, hungary`

### .getlocation

This command does not accept any parameters, it returns the saved location for the invoking nickname.

### .remlocation

This command removes the location from the database for the invoking nick name.

## .version

Echoes the BOT version in the channel.

## .help

Echoes a useful help information in private message.

# URI echo

The BOT will look up the **title** of any URI pasted into the channel starting with "http". Currently it only triggers on that string so, for example (http...) will not be looked up.

If the content type does not have any title, then Photter will silently ignore it.