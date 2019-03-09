# Prerequisites

The installation of this BOT is done as a **non-root** user.

The expected working directory is **~/common-lisp** for the followings.

Currently the installation only works with a GIT checkout, and loading the packages with [quicklisp](https://www.quicklisp.org/beta/).

[Steel Bank Common Lisp](http://www.sbcl.org/) is the recommended Common Lisp implementation.

On Debian or Ubuntu it can be installed by the following command:

`apt install sbcl`

Quicklisp can be downloaded from their homepage with the following command:

`curl -O https://beta.quicklisp.org/quicklisp.lisp`

Load quicklisp in the SBCL REPL:

`sbcl --load quicklisp.lisp`

In the SBCL REPL type:

`(quicklisp-quickstart:install)`

Quicklisp should be loaded with the SBCL, it will set up the init file:

`(ql:add-to-init-file)`

Exit from the SBCL REPL:

`(exit)`

The API KEY for [APIXU](https://www.apixu.com) must be placed to the user config directory:

`echo "<api key>" > ~/.config/apixu.apikey`

# Installation

`mkdir ~/common-lisp`

`cd ~/common-lisp`

`git checkout git@github.com:tmolnar0831/photter.git`

My [CL-APIXU](https://github.com/tmolnar0831/cl-apixu) package is a **dependency**:

`git checkout git@github.com:tmolnar0831/cl-apixu.git`

# Starting the bot and connecting to IRC

Run `sbcl`, and then in the SBCL REPL:

`(ql:quickload :photter)`

`(photter:main :nick "photter-bot" :channel "#bot-room" :password "bot-pass!")`

Join to **multiple channels** at the same time:

`(photter:main :nick "photter-bot" :channel (list "#bot-room1" "#bot-room2"))`

If the bot needs to authenticate via **NickServ**:

`(photter:main :nick "nick" :password "nickserv password")`

To stop the BOT type Ctrl + C.

# Alternative way to start the BOT

As an alternative way a `start.lisp` file can be created with the following content:

```
(ql:quickload :swank)
(swank:create-server :dont-close t)
(ql:quickload :photter)
(photter:main :nick "photter-bot" :channel "#bot-room")
(sb-ext:quit)
```

Then the BOT can be started with the following command:

`sbcl --load start.lisp`