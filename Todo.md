The error checking must look like this:

`(if (eql 200 (assoc :cod answer)) answer (error …))`
