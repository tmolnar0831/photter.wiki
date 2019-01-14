# Add a Readme file to the repo

# Use one system in the asdf file

The tmolnar0831.photter.asd will be used instead of photter.asd.

`cp photter.asd photter.asd.old`

`cp tmolnar0831.photter.asd photter.asd`

# The error checking must look like this

`(if (eql 200 (assoc :cod answer)) answer (error …))`

# The return-* functions must be reworked

Maybe instead of return-* there must be getters?

# Create a Makefile for the project

Easier to build the software...