### v1.6
* Merge changes from upstream v1.7.3, v1.7.4 and v1.8.0:
	* Support for `$elemMatch` find operator
	* Support for `$min` and `$max` update operators
	* If `false/undefined/null` is passed as callback to CRUD functions, the executor doesn't get stuck anymore.
	* Timestamped databases now keep `createdAt` after an update that's a complete document replacement.
	* Fixed edge behavior where in updates `false/undefined/null` fields were treated as non-existent fields and replaced by a nested object when dot-notation was followed. For example for the document `{ nested: false }` and the update query `{ $set: { 'nested.really': 42 } }`, NewDB was wronlgy returning `{ nested: { really: 42 } }` and now returns `{ nested: false }`.
	* Fixed edge behavior where in updated nested objects were created on the fly while following dot notation for `$unset` modifier. For example for the document `{ hello: 'world' }` and the query `{ $unset: { 'nested.really': true } }`, NeDB was wrongly returning `{ hello: 'world', nested: {} }` and now returns `{ hello: 'world' }`.
	* Projection work with embedded documents and dot notation.
	* **BREAKING** update callback signature is now coherent in all cases.
	  * v1.6 and onwards signature: `(err, numAffected, affectedDocuments, upsert)`
	    * For an upsert, `affectedDocuments` contains the inserted document and the `upsert` flag is set to `true`.
	    * For a standard update with `returnUpdatedDocs` flag set to `false`, `affectedDocuments` is not set.
	    * For a standard update with `returnUpdatedDocs` flag set to `true` and `multi` to `false`, `affectedDocuments` is the updated document.
	    * For a standard update with `returnUpdatedDocs` flag set to `true` and `multi` to `true`, `affectedDocuments` is the array of updated documents.
	  * v1.5.1 and prior signature: `(err, numAffected, affectedDocuments)`
	    * For an upsert, `affectedDocuments` is the inserted document and no `upsert` flag is set.
	    * For a standard update with `returnUpdatedDocs` set to `true` the array of updated documents is returned, even if `multi` is `false`.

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