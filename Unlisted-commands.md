Commands that are not listed in the "official" commandlist because they are either for development purposes or redundant in some form.

##Commands

####set <<key>> <<value>>

Writes a new _value_ to _key_ in the Settings file. Useful for changing settings that aren't in the settings menu.

####run <<class.function()>>

Allows you to run _any_ function or method in the Columbus code. 

####listvars

Runs the ahk command [listvars](http://ahkscript.org/docs/commands/ListVars.htm)

####mail

Runs the default mail application with a subject line saying "Columbus - for developer".


####reload

Runs the ahk command [reload](http://ahkscript.org/docs/commands/Reload.htm). It's a fast way to restart Columbus.


####uninstall

First part deletes every file except for the main file, second part is followed by a confirmation msgbox and deletes the main file.