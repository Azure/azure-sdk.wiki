Link to video (2019-SEP-26): https://msit.microsoftstream.com/video/757971a1-b982-47bd-b4bf-4c474483dbe8

## Notes

* Laurent gave an overview of the batching operations in storage-blobs (python)
* Use `response[x].raise_for_status` to throw an error.
    * KV doesn't like `raise_for_status`, maybe `is_error` returning a Boolean?
    * We should not be inventing a new primitive type.
* Batching is a very specialized performance boost - really for the top 1% or less of customers on Storage.
* The C# version is very different - allows multiple containers in same batch.
* Concerns about batch size - the customer can't write code that won't fail at some point.
* Concern around forwards compatibility if the service moves towards heterogenous batches - storage team doesn't want it.  OData supports it, though, as does Azure Tables.
* The last example looks just like any other API.  This is good in the case of storage, but falls apart when models are returned.
* Batch authentication in storage - it's the same as all the other requests.
* Maybe batching should be in a separate package for storage?  It is a less than 1% feature, after all.
* Should this be considered a management operation, or a data operation?
* What do competitive products do for batching?  Is there inspiration to be had in prior art?
* Maybe use option 1 with some adjustments in KC brain storm?
* Suggest `batch.delete()` renamed to `batch.deleteBlob()`.
* Preview will have 2 packages; we can smash them together if needed later on (by GA).
* We want to throw on error by default.
* Should we have the convenience methods on `BatchClient`?

## Action Items
* @tg-msft will email the `BatchClient` API listing.
* @johanste will send out a couple of links on competitive information.