This is for the DESIGN DECISION change as of commit - https://github.com/Noitidart/jscFileWatcher/commit/b156a59c7e8073cac65a8e8c711cf574043cbd92 - and going forward.

### Perf Enhancements
* [ ] Move the `gfile` and `mon` calls from mainthread to worker, and send to mainthread just the `strOfPtr`.
* [ ] For Windows, figure out why I'm having to wait 1s between removing last path and terminating that poll worker

### Wishlist
* [ ] See if its possible to get Gio working from ChromeWorker, I didn't look deep into it, but with my mainthread method simply ported to worker it would crash. as of jul 14, 2016. should ldb/gdb this and see if its the callback issue.

### Todo
* [ ] Cap GIO to watching 64 paths per watcher