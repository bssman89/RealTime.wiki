Here are the plugin's commands:

## Main Commands

##### `/realtime`
> Shows plugin info and a list of sub-commands.  
> You can use /rt as a shorthand alias.

##### `/realtime syncworld <world> [<profile>]`
> Begins syncing the chosen world.  
> Permission: *realtime.mod*

##### `/realtime forgetworld <world>`
> Stops syncing the chosen world.  
> Permission: *realtime.mod*

##### `/realtime forcesync`
> Manually updates the game time and weather.  
> Permission: *realtime.mod*

##### `/realtime fetchweather`
> Manually fetches the current real-life using openweathermap.org.  
> Permission: *realtime.mod*

## Settings Commands

##### `/realtime getsynctime [<profile>]`
> Gets whether or not time is being synced.  
> Permission: *realtime.mod*

##### `/realtime gettimezero [<profile>]`
> Gets the real-life time of gametime 0.  
> Permission: *realtime.mod*

##### `/realtime gettimeoffset [<profile>]`
> Gets the ticks ahead that gametime is from real-life.  
> Permission: *realtime.mod*

##### `/realtime gettimespeed [<profile>]`
> Gets the speed multiplier of gametime from real-life.  
> Permission: *realtime.mod*

##### `/realtime getsyncweather [<profile>]`
> Gets whether or not weather is being synced.  
> Permission: *realtime.mod*

##### `/realtime getweathercity [<profile>]`
> Gets the real-life city that weather is being synced to.  
> Permission: *realtime.mod*

##### `/realtime setsynctime (true|false) [<profile>]`
> Sets weather or not time is being synced.  
> Permission: *realtime.mod*

##### `/realtime settimezero <datetime> [<profile>]`
> Sets the real-life time of gametime 0.  
> Time zero should be in the ISO date-time format.  
> Permission: *realtime.mod*

##### `/realtime settimeoffset <ticks> [<profile>]`
> Sets the ticks ahead that gametime is from real-life.  
> Ticks must be an integer.  
> Permission: *realtime.mod*

##### `/realtime settimespeed <multiplier> [<profile>]`
> Sets the speed multiplier of gametime from real-life.  
> Multiplier must be a non-zero real number.  
> Permission: *realtime.mod*

##### `/realtime setsyncweather (true|false) [<profile>]`
> Sets whether or not weather is being synced.  
> Permission: *realtime.mod*

##### `/realtime setweathercity <"city..."> [<profile>]`
> Sets the real-life city that weather is being synced to.  
> City should quoted if it contains spaces.  
> Permission: *realtime.mod*

##### `/realtime setweathercity <"city..."> [<profile>]`
> Sets the real-life city that weather is being synced to.  
> City should be quoted if it contains spaces.  
> IMPORTANT: read the [Weather Sync](https://github.com/bssman89/RealTime/wiki/Weather-Sync) page if you are having trouble.  
> Permission: *realtime.mod*

##### `/realtime listprofiles`
> Shows a list of all settings profiles that have custom values.  
> Permission: *realtime.mod*

##### `/realtime copyprofile <from> <to>`
> Copies all the settings from one profile to another.  
> Permission: *realtime.mod*

##### `/realtime clearprofile <profile>`
> Deletes all the set values for a profile.  
> Permission: *realtime.mod*

## Config Commands

##### `/realtime reloadconfig`
> Reloads the plugin's config file, loosing any unsaved changes in memory.  
> Permission: *realtime.admin*

##### `/realtime saveconfig`
> Saves any changes in memory to the plugin's config file.  
> Permission: *realtime.admin*

