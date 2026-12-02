# Maroon

A data-storage library intended for offline, peer-to-peer, occasionally-connected machines, using sync-friendly file storage methods. Data sync is delegated to third-party services like Dropbox or OneDrive.

Maroon will write data to one file per machine, and keeps a history of edits as "revisions", so that any other machine can write a new revision of a record without creating conflicting file updates.
If apps are working from an old version of another machine's history, there may be gaps in the revision chain, or an old revision may be mistakenly used as the basis for an edit. As such, there is also a
mechanism for merging conflicting revisions together into a new revision.

## Why is it called "Maroon"?

Two reasons. One, on the colour wheel, maroon is opposite sky blue, also known as "azure". Since Maroon is meant to be a data storage option that doesn't rely on
the cloud or even on servers, it is opposite that. Two, I'm from Queensland, where maroon is our state colour. :) #73182C

## Why use it?

Because sometimes the internet isn't available, or sometimes the servers are down. If your data is local, you're still able to work, and synchronisation can happen later. If you use a monolithic database for storage, and you (or your team) make any changes while offline, then try to sync later, you'll get conflicts at the whole-file level. With Maroon, your changes stay in your own shard of the database, and are aggregated when read later. Conflicting edits may still happen at the record level, but you can keep using and updating the data either way.

## History

- 2019-03-21: Build 0.1.2.1 
	- Better conflict detection.
	- Fixed path use in SharpListSerialiser.
- 2019-03-27: Build 0.2.0.3
	- Previous revision GUIDs rather than integers.
	- Patched to fix conflict resolution.
	- Patched to fix disk file management.
	- Patched to optimise conflict detection algorithm.
- 2019-06-03: Build 0.2.0.4 
	- Patched to fix null reference in NoteDiskMapper.
- 2019-06-13: Build 0.2.1.1
	- ImportHash field.
	- Fix for null reference in ActionItemDiskMapper.
- 2019-06-27: Build 0.2.2
	- Fixed ActionItemDiskMapper to leave files unchanged during read. 
	- Updated MergeDiskRepository handling of unsaved changes.
- 2020-09-14: Build 0.3.0.1
	- Patch: Fixed OriginXmlSerialiser to read data on disk before saving a list of updates.
- 2020-09-15: Build 0.3.0.2
	- Fixed OriginXmlSerialiser to save a dictionary.
- 2020-10-29: Build 0.4.0.0
	- Added IDiskMapper interface for mappers to specify file name on every operation.
	- Updated MergeDiskRepository and OriginDiskRepository to use one IDiskMapper instance for main and change storage.
- 2021-09-09: Build 0.4.3
	- Fixed lazy-load in SingleOriginRepository.
- 2025-12-31: Build 0.5.0.0
	- Update to .NET 10 and new repository/data store code.
- 2026-01-28: Build 0.5.1.0
	- Add an affected items count return to the Compress operation.
- 2026-02-18: Build 0.5.2.0
	- Add method to get compressible revision IDs to see when compression might save space.
- 2026-07-02: Build 0.5.3.0
	- Update OriginShardRepository reload logic.
- 2026-07-31: Build 0.5.4.0
	- Fix exception on obsolete revision search.
- 2026-08-10: Build 0.5.5.0
	- Fix Update methods to always bump the version IDs.
- 2026-12-02: Build 0.5.6.0
	- Fix time log CSV headers.
