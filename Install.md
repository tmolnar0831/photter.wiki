# Prerequisites

The installation of this bot is done as a simple (non-root) user.

Currently the installation only works with git checkout, and loading the packages with [quicklisp](https://www.quicklisp.org/beta/).

[Steel Bank Common Lisp](http://www.sbcl.org/) is the recommended Common Lisp implementation.

`apt install sbcl`

Quicklisp can be installed from their homepage.

`curl -O https://beta.quicklisp.org/quicklisp.lisp`

Installing quicklisp for SBCL.

`sbcl --load quicklisp.lisp`


In the REPL:

`(quicklisp-quickstart:install)`

Quicklisp should be loaded with SBCL:

`(ql:add-to-init-file)`

Exit from the REPL with

`(exit)`

The API KEY for OpenWeatherMap must be put to the user config:

`~/.config/openweathermap.apikey`

# Installing the BOT

`mkdir ~/common-lisp`

`cd ~/common-lisp`

`git checkout git@github.com:tmolnar0831/photter.git`

In the `photter.lisp` the 

`(defvar *channel* "#iron-bottest-room")`

must be changed to the room the BOT should join to!

Run `sbcl` then in the REPL:

`(ql:quickload :photter)`

`(photter:main :nick "photter-bot")`