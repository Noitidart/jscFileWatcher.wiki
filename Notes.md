This is for the DESIGN DECISION change as of commit - https://github.com/Noitidart/jscFileWatcher/commit/b156a59c7e8073cac65a8e8c711cf574043cbd92 - and going forward.

### About this design iteration versus the old iteration
* Easily maintainable, based on com common submodules of `ostypes` and `Comm`. The old iteration was based on PromiseWorker.jsm uniquely hacked just for this.
* No more timed poll, it is infinite poll, and interrupted by pipe/pipe-equivalent.
* No more mutex, and C strings, man that got messy
* Greatly improved performance
  * Old iteration was a worker per watcher (if it needed a polling thread). Now worker for as many watchers, just as long as it doesnt hit the platform dependent thread limit for active watchers.
  * Each watch is not tied to a watcherid anymore. So if multiple watchers have `addPath`ed for a same path, it won't add more platform watchers, that single watcher will just inform all the callbacks
* The improved performance has the bonus side-effect so that watcher instances are not limited to 64 paths (I had limited it to 64 in old version because Windows could do 64 max per thread)

### Important Note
* I am not yet handling sub-directories. Mac and Windows watch subdirs by default, so what I currently do, is if the subdir is not being watched, I just discard the event and don't deliver it to callback. So you can watch say `/Desktop` and then add a path for `/Desktop/blah` BUT BUT BUT BUT BUT you MUST `removePath` `/Desktop/blah` BEFORE `removePath` on `/Desktop`. So for this version, just avoid watching overlapping paths, I know  it's a stuipd thing, but I didn't have this need so didn't bother with this part. It should be easy to do, the way jscFileWatcher is currently setup, is that adding this logic should just be in the non-platform API part, so you won't have to get involved with the js-ctypes. PR welcome for this!

## Todo
### Perf Enhancements
* [ ] Move the `gfile` and `mon` calls from mainthread to worker, and send to mainthread just the `strOfPtr`.
* [ ] For Windows, figure out why I'm having to wait 1s between removing last path and terminating that poll worker

### Wishlist
* [ ] See if its possible to get Gio working from ChromeWorker, I didn't look deep into it, but with my mainthread method simply ported to worker it would crash. as of jul 14, 2016. should ldb/gdb this and see if its the callback issue.