This is for the DESIGN DECISION change as of commit - https://github.com/Noitidart/jscFileWatcher/commit/b156a59c7e8073cac65a8e8c711cf574043cbd92 - and going forward.

### Important Note
* I am not yet handling sub-directories. Mac and Windows watch subdirs by default, so what I currently do, is if the subdir is not being watched, I just discard the event and don't deliver it to callback. So you can watch say `/Desktop` and then add a path for `/Desktop/blah` BUT BUT BUT BUT BUT you MUST `removePath` `/Desktop/blah` BEFORE `removePath` on `/Desktop`. So for this version, just avoid watching overlapping paths, I know  it's a stuipd thing, but I didn't have this need so didn't bother with this part. It should be easy to do, the way jscFileWatcher is currently setup, is that adding this logic should just be in the non-platform API part, so you won't have to get involved with the js-ctypes. PR welcome for this!

### Perf Enhancements
* [ ] Move the `gfile` and `mon` calls from mainthread to worker, and send to mainthread just the `strOfPtr`.
* [ ] For Windows, figure out why I'm having to wait 1s between removing last path and terminating that poll worker

### Wishlist
* [ ] See if its possible to get Gio working from ChromeWorker, I didn't look deep into it, but with my mainthread method simply ported to worker it would crash. as of jul 14, 2016. should ldb/gdb this and see if its the callback issue.