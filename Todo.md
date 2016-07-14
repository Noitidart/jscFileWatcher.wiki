This is for the DESIGN DECISIOn change as of commit - https://github.com/Noitidart/jscFileWatcher/commit/b156a59c7e8073cac65a8e8c711cf574043cbd92 - and going forward.

### Perf Enhancements
* [ ] Move the `gfile` and `mon` calls from mainthread to worker, and send to mainthread just the `strOfPtr`.