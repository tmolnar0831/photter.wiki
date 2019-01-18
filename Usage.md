# Available commands

## .weather

This is the main command of the bot. It accepts a single city like

`.weather barcelona`

Or a city name followed by a two digit country code like

`.weather madrid es`

It is possible to use state or province name after the city as well like

`.weather millinocket maine`

It is also possible to use multi word city names, in this case the country code or state name is **mandatory**.

`.weather smiths falls ontario`

Calling the command without any parameter will trigger the bot to look up the location data in its database for the invoking nickname if it previously set the location data with `.setlocation`.

## .setlocation