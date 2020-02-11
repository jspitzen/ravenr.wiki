Todos
1. Finish branch 10 (sending all errors and warnings to sentry, at least errors fully working)
2. Make stacktrace working for errors (send to sentry and print to console)

Then: fix sentry logging of warnings and make stacktrace work for warnings
1. First try by using options(warning.expression=...), but stacktrace could be hard (maybe options(warn=1) helps?)
2. Hacky alternative: try converting warnings to errors in options(warn=2) and detecting those are warnings (but code should not stop executing, can this be done?)

Possibly after:
- Make it work for messages as well