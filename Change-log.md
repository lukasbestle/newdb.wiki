#### v1.5.1
* Merge changes from upstream v1.7.2:
	* Support for `$slice` operator in cunjunction with `$push` and `$each`

### v1.5
* Merge changes from upstream v1.7.0 and v1.7.1:
	* Support for TTL indexes able to expire and remove documents after a given period of time

#### v1.4.1
* Merge changes from upstream v1.6.1 and v1.6.2:
	* Support for custom string comparison functions, for international datastores (JavaScript's built-in function does not play nice with accented letters in particular).
	* Can perform a direct array match on array fields.
	* Datastores fires an `compaction.done` event whenever a compaction operation finishes.

### v1.4
* Merge changes from upstream v1.6.0:
	* Lots of housekeeping!

#### v1.3.1
* Merge changes from upstream v1.5.1:
	* Throw and use Error objects as errors instead of plain Javascript strings or objects, to provide more information to consumers (in particular `err.stack`).

### v1.3
* Merge changes from upstream v1.5.0:
	* Flush data to disk whenever datafile is compacted to ensure no data loss possible in case of a server crash.

#### v1.2.2
* Includes a build of the browser version based on the changes from the last version

*This version has been unpublished because of cross-platform issues in NeDB, which is why NeDB v1.4.1 and v1.4.2 have also been unpublished. See [this post by Louis](https://github.com/louischatriot/nedb/issues/235#issuecomment-157667851) for more information.*

#### v1.2.1
* Merge changes from upstream v1.4.1 and v1.4.2:
	* Flush data to disk whenever datafile is compacted to ensure no data loss possible in case of a server crash.
* NewDB is now available via Bower (`bower install newdb`)
* NewDB is now automatically tested with Travis CI

*This version has been unpublished because of cross-platform issues in NeDB, which is why NeDB v1.4.1 and v1.4.2 have also been unpublished. See [this post by Louis](https://github.com/louischatriot/nedb/issues/235#issuecomment-157667851) for more information.*

### v1.2
* Merge changes from upstream v1.4.0:
	* Don't use crash safe file write on the browser to increase storage limit twofold
	* Use `localforage` to store data, selects the best method available (IndexedDB, WebSQL or localStorage). In most cases that means a lot of data can be stored, typically in hundreds of MB.

**WARNING**: the storage system changed between v1.1 and v1.2 and is NOT back-compatible! Your application needs to resync client-side when you upgrade NewDB.

### v1.1
* Merge changes from upstream v1.3.0:
	* Added document timestamping
	* Fixed rare bug causing side effects on user data

## v1
* Initial release based on [NeDB](https://github.com/louischatriot/nedb) v1.2.1
* Add feature that allows storing metadata inside your datastore files
* Implement a callback after compaction completes