# DownloadsApi

All URIs are relative to *https://api.torbox.app*

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getDownloadList**](DownloadsApi.md#getDownloadList) | **GET** /v1/api/downloads/mylist | Get Download List |
| [**searchDownloads**](DownloadsApi.md#searchDownloads) | **GET** /v1/api/downloads/search | Search Downloads |


<a id="getDownloadList"></a>
# **getDownloadList**
> GetDownloadListResponse getDownloadList(bypassCache, offset, limit, files, active, cached, airlocked, hasTags, tag, tagMatch, downloadState, progress, downloadSpeed, eta, size, type, torrentId, usenetId, webdlId)

Get Download List

### Overview  Gets the user&#39;s torrents, usenet downloads and web downloads in one list, newest first. Each item has the same fields as in the list of its own type (Get Torrent List, Get Usenet List, Get Web Download List), plus &#x60;download_type&#x60;, which is &#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;, and minus a few that are left out: &#x60;auth_id&#x60; and &#x60;server&#x60; on every item, &#x60;long_term_seeding&#x60; and &#x60;download_path&#x60; on torrents, and &#x60;download_id&#x60; on usenet and web downloads. Unlike those lists, &#x60;files&#x60; defaults to false here, so items leave out &#x60;files&#x60; and &#x60;expires_at&#x60; unless you send &#x60;files&#x3D;true&#x60;. Web downloads are spelled &#x60;webdl&#x60; here, in &#x60;download_type&#x60; and in the &#x60;type&#x60; filter.  ### Order and paging  Items are sorted by &#x60;created_at&#x60;, newest first. Items created at the same moment are ordered by type (torrents, then usenet downloads, then web downloads), then by &#x60;id&#x60;, highest first. Torrents with no &#x60;created_at&#x60; come last. &#x60;offset&#x60; and &#x60;limit&#x60; page through the sorted list, and a response holds at most &#x60;limit&#x60; items. The list is read live, so it always shows the current state of each download.  ### Filtering  Every filter is optional. Several filters combine with AND: an item is returned only when it matches all of them, for example &#x60;?type&#x3D;torrent&amp;type&#x3D;usenet&amp;cached&#x3D;true&#x60;. &#x60;offset&#x60; and &#x60;limit&#x60; then page through the matching items.  - &#x60;type&#x60; can be repeated, and keeps only those download types.  - &#x60;torrent_id&#x60;, &#x60;usenet_id&#x60; and &#x60;webdl_id&#x60; can each be repeated, and limit the list to the items they name: &#x60;?torrent_id&#x3D;5&amp;torrent_id&#x3D;9&amp;usenet_id&#x3D;12&#x60; returns at most those three items. Types with no ids given are left out. Ids that don&#39;t exist, or that belong to another user, are simply missing from the list. They combine with every other filter, so &#x60;?type&#x3D;usenet&amp;torrent_id&#x3D;5&#x60; returns an empty list.  - &#x60;tag&#x60; can be repeated (&#x60;?tag&#x3D;favorite&amp;tag&#x3D;important&#x60;). With &#x60;tag_match&#x3D;any&#x60;, the default, an item needs at least one of the tags. With &#x60;tag_match&#x3D;all&#x60; it needs every one of them. Tags are compared ignoring case.  - &#x60;download_state&#x60; can be repeated, and matches the whole state exactly, ignoring case. Give the full text, for example &#x60;failed (uploading)&#x60;: &#x60;failed&#x60; alone does not match it. The states differ by type; see the list endpoint of each type for its common states.  - The number filters (&#x60;progress&#x60;, &#x60;download_speed&#x60;, &#x60;eta&#x60; and &#x60;size&#x60;) take &#x60;op:number&#x60; values, where &#x60;op&#x60; is &#x60;gt&#x60; (greater than), &#x60;gte&#x60; (at least), &#x60;lt&#x60; (less than), &#x60;lte&#x60; (at most) or &#x60;eq&#x60; (equal to). Repeat a filter to combine comparisons: &#x60;?eta&#x3D;gte:60&amp;eta&#x3D;lt:3600&#x60; returns items with an ETA of at least one minute and under one hour. Every comparison must hold. &#x60;progress&#x60; accepts decimals (&#x60;progress&#x3D;gte:0.5&#x60;); the other filters take whole numbers. An item with no value for the field never matches. &#x60;eq&#x60; compares decimals exactly, so on &#x60;progress&#x60; it is meant for &#x60;eq:0&#x60; and &#x60;eq:1&#x60;.  - Bounds that contradict each other, such as &#x60;progress&#x3D;gt:0.9&amp;progress&#x3D;lt:0.1&#x60;, return an empty list.  - Torrent-only filters (&#x60;private&#x60;, &#x60;seed&#x60;, &#x60;has_magnet&#x60;, &#x60;seeds&#x60;, &#x60;peers&#x60;, &#x60;upload_speed&#x60;, &#x60;ratio&#x60;) are not available here and are ignored. Use Get Torrent List for them.  - A value of the wrong type, such as &#x60;size&#x3D;gt:abc&#x60;, &#x60;size&#x3D;100&#x60; (no operator), &#x60;size&#x3D;gt:1.5&#x60; (a decimal for a whole-number field), &#x60;type&#x3D;webdownload&#x60; or &#x60;tag_match&#x3D;some&#x60;, returns a 422 response in FastAPI&#39;s validation error format (&#x60;{\&quot;detail\&quot;: [...]}&#x60;), not the usual response.  ### Authorization  Requires an API key using the Authorization Bearer Header. 

### Example
```kotlin
// Import classes:
//import app.torbox.sdk.infrastructure.*
//import app.torbox.sdk.models.*

val apiInstance = DownloadsApi()
val bypassCache : kotlin.Boolean = true // kotlin.Boolean | Accept cached data only if it is at most 3 seconds old.
val offset : kotlin.Long = 789 // kotlin.Long | Determines how many matching items to skip. Default is 0. Optional.
val limit : kotlin.Long = 789 // kotlin.Long | Determines the number of items to recieve per request. Default is 1000. Optional.
val files : kotlin.Boolean = true // kotlin.Boolean | Include each item's `files` and `expires_at`. Default is false, so the list leaves them out unless you set `files=true`. Optional.
val active : kotlin.Boolean = true // kotlin.Boolean | Shows only active (true) or only inactive (false) downloads. Optional.
val cached : kotlin.Boolean = true // kotlin.Boolean | Shows only cached (true) or only uncached (false) downloads. Optional.
val airlocked : kotlin.Boolean = true // kotlin.Boolean | Shows only airlocked (true) or only not airlocked (false) downloads. Optional.
val hasTags : kotlin.Boolean = true // kotlin.Boolean | Shows only downloads with at least one tag (true), or with no tags (false). Optional.
val tag : kotlin.collections.List<kotlin.String> =  // kotlin.collections.List<kotlin.String> | Shows only downloads with these tags, ignoring case. Repeat it for several tags. Optional.
val tagMatch : kotlin.String = tagMatch_example // kotlin.String | How several tags match. `any` (the default) needs one of them, `all` needs every one. Optional.
val downloadState : kotlin.collections.List<kotlin.String> =  // kotlin.collections.List<kotlin.String> | Shows only downloads in one of these download states. Exact match, ignoring case. Repeat it for several states. Optional.
val progress : kotlin.collections.List<kotlin.String> =  // kotlin.collections.List<kotlin.String> | Shows only downloads whose progress, from 0 to 1, passes every comparison given. Each value is `op:number`. Repeat it to combine comparisons, for example `progress=gte:0.5&progress=lt:1`. Optional.
val downloadSpeed : kotlin.collections.List<kotlin.String> =  // kotlin.collections.List<kotlin.String> | Shows only downloads whose download speed, in bytes per second, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons. Optional.
val eta : kotlin.collections.List<kotlin.String> =  // kotlin.collections.List<kotlin.String> | Shows only downloads whose ETA, in seconds, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons, for example `eta=gte:60&eta=lt:3600`. Optional.
val size : kotlin.collections.List<kotlin.String> =  // kotlin.collections.List<kotlin.String> | Shows only downloads whose size, in bytes, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons. Optional.
val type : kotlin.collections.List<kotlin.String> =  // kotlin.collections.List<kotlin.String> | Shows only these download types, `torrent`, `usenet` or `webdl`. Repeat it for several types. Optional.
val torrentId : kotlin.collections.List<kotlin.Long> =  // kotlin.collections.List<kotlin.Long> | Shows only the torrents with these ids. Repeat it for several ids. Optional.
val usenetId : kotlin.collections.List<kotlin.Long> =  // kotlin.collections.List<kotlin.Long> | Shows only the usenet downloads with these ids. Repeat it for several ids. Optional.
val webdlId : kotlin.collections.List<kotlin.Long> =  // kotlin.collections.List<kotlin.Long> | Shows only the web downloads with these ids. Repeat it for several ids. Optional.
try {
    val result : GetDownloadListResponse = apiInstance.getDownloadList(bypassCache, offset, limit, files, active, cached, airlocked, hasTags, tag, tagMatch, downloadState, progress, downloadSpeed, eta, size, type, torrentId, usenetId, webdlId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DownloadsApi#getDownloadList")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DownloadsApi#getDownloadList")
    e.printStackTrace()
}
```

### Parameters
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **bypassCache** | **kotlin.Boolean**| Accept cached data only if it is at most 3 seconds old. | [optional] [default to false] |
| **offset** | **kotlin.Long**| Determines how many matching items to skip. Default is 0. Optional. | [optional] [default to 0L] |
| **limit** | **kotlin.Long**| Determines the number of items to recieve per request. Default is 1000. Optional. | [optional] [default to 1000L] |
| **files** | **kotlin.Boolean**| Include each item&#39;s &#x60;files&#x60; and &#x60;expires_at&#x60;. Default is false, so the list leaves them out unless you set &#x60;files&#x3D;true&#x60;. Optional. | [optional] [default to false] |
| **active** | **kotlin.Boolean**| Shows only active (true) or only inactive (false) downloads. Optional. | [optional] |
| **cached** | **kotlin.Boolean**| Shows only cached (true) or only uncached (false) downloads. Optional. | [optional] |
| **airlocked** | **kotlin.Boolean**| Shows only airlocked (true) or only not airlocked (false) downloads. Optional. | [optional] |
| **hasTags** | **kotlin.Boolean**| Shows only downloads with at least one tag (true), or with no tags (false). Optional. | [optional] |
| **tag** | [**kotlin.collections.List&lt;kotlin.String&gt;**](kotlin.String.md)| Shows only downloads with these tags, ignoring case. Repeat it for several tags. Optional. | [optional] |
| **tagMatch** | **kotlin.String**| How several tags match. &#x60;any&#x60; (the default) needs one of them, &#x60;all&#x60; needs every one. Optional. | [optional] [default to TagMatch.any] [enum: any, all] |
| **downloadState** | [**kotlin.collections.List&lt;kotlin.String&gt;**](kotlin.String.md)| Shows only downloads in one of these download states. Exact match, ignoring case. Repeat it for several states. Optional. | [optional] |
| **progress** | [**kotlin.collections.List&lt;kotlin.String&gt;**](kotlin.String.md)| Shows only downloads whose progress, from 0 to 1, passes every comparison given. Each value is &#x60;op:number&#x60;. Repeat it to combine comparisons, for example &#x60;progress&#x3D;gte:0.5&amp;progress&#x3D;lt:1&#x60;. Optional. | [optional] |
| **downloadSpeed** | [**kotlin.collections.List&lt;kotlin.String&gt;**](kotlin.String.md)| Shows only downloads whose download speed, in bytes per second, passes every comparison given. Each value is &#x60;op:number&#x60;, with a whole number. Repeat it to combine comparisons. Optional. | [optional] |
| **eta** | [**kotlin.collections.List&lt;kotlin.String&gt;**](kotlin.String.md)| Shows only downloads whose ETA, in seconds, passes every comparison given. Each value is &#x60;op:number&#x60;, with a whole number. Repeat it to combine comparisons, for example &#x60;eta&#x3D;gte:60&amp;eta&#x3D;lt:3600&#x60;. Optional. | [optional] |
| **size** | [**kotlin.collections.List&lt;kotlin.String&gt;**](kotlin.String.md)| Shows only downloads whose size, in bytes, passes every comparison given. Each value is &#x60;op:number&#x60;, with a whole number. Repeat it to combine comparisons. Optional. | [optional] |
| **type** | [**kotlin.collections.List&lt;kotlin.String&gt;**](kotlin.String.md)| Shows only these download types, &#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;. Repeat it for several types. Optional. | [optional] [enum: torrent, usenet, webdl] |
| **torrentId** | [**kotlin.collections.List&lt;kotlin.Long&gt;**](kotlin.Long.md)| Shows only the torrents with these ids. Repeat it for several ids. Optional. | [optional] |
| **usenetId** | [**kotlin.collections.List&lt;kotlin.Long&gt;**](kotlin.Long.md)| Shows only the usenet downloads with these ids. Repeat it for several ids. Optional. | [optional] |
| **webdlId** | [**kotlin.collections.List&lt;kotlin.Long&gt;**](kotlin.Long.md)| Shows only the web downloads with these ids. Repeat it for several ids. Optional. | [optional] |

### Return type

[**GetDownloadListResponse**](GetDownloadListResponse.md)

### Authorization


Configure ApiKey statically:
```kotlin
ApiClient.accessToken = ""
```
Configure ApiKey dynamically:
```kotlin
apiInstance.accessTokenProvider = { "" }
```

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="searchDownloads"></a>
# **searchDownloads**
> SearchDownloadsResponse searchDownloads(query, offset, limit, files, type, cached, tag)

Search Downloads

### Overview  Searches the user&#39;s torrents, usenet downloads and web downloads by name and by file name, and returns the matches newest first. The items have the same fields and the same order as in Get Download List: each has &#x60;download_type&#x60; (&#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;), and &#x60;files&#x60; defaults to false, so items leave out &#x60;files&#x60; and &#x60;expires_at&#x60; unless you send &#x60;files&#x3D;true&#x60;. Nothing is cached, so results always show the current state of each download.  ### How the query matches  - &#x60;query&#x60; is split into words on whitespace. Every word must appear, in any order, and case is ignored.  - A word matches any part of the text, as a plain substring. Dots, dashes and underscores are ordinary characters, not word breaks, and &#x60;%&#x60; and &#x60;_&#x60; match only themselves.  - An item matches when its name holds every word, or when the file name of one of its files holds every word.  - Only the file&#39;s own name is searched, not its folder. Downloads with many files that are stored as a single zip only have that zip&#39;s name, &#x60;{name}.zip&#x60;, to match.  - Hashes, links, paths and tags are not searched. Use &#x60;tag&#x60; to narrow by tag.  - &#x60;query&#x60; must have 1 to 200 characters after trimming spaces, and at most 10 different words. Otherwise, or when &#x60;query&#x60; is missing, the response is a 422 in FastAPI&#39;s validation error format (&#x60;{\&quot;detail\&quot;: [...]}&#x60;), not the usual response.  ### Filtering and paging  - &#x60;type&#x60; can be repeated, and keeps only those download types.  - &#x60;cached&#x60; keeps only cached (true) or uncached (false) items.  - &#x60;tag&#x60; can be repeated (&#x60;?tag&#x3D;favorite&amp;tag&#x3D;important&#x60;), and keeps items with at least one of the tags, ignoring case.  - Filters combine with the query by AND. &#x60;offset&#x60; and &#x60;limit&#x60; then page through the matches, and a response holds at most &#x60;limit&#x60; items.  - A value of the wrong type, such as &#x60;type&#x3D;webdownload&#x60; or &#x60;cached&#x3D;maybe&#x60;, returns a 422 response in FastAPI&#39;s validation error format.  ### Authorization  Requires an API key using the Authorization Bearer Header. 

### Example
```kotlin
// Import classes:
//import app.torbox.sdk.infrastructure.*
//import app.torbox.sdk.models.*

val apiInstance = DownloadsApi()
val query : kotlin.String = query_example // kotlin.String | The words to find in the download's name or in one of its file names, ignoring case. Every word must appear. 1 to 200 characters and at most 10 words. Required.
val offset : kotlin.Long = 789 // kotlin.Long | Determines how many matching items to skip. Default is 0. Optional.
val limit : kotlin.Long = 789 // kotlin.Long | Determines the number of items to receive per request. Default is 1000. Optional.
val files : kotlin.Boolean = true // kotlin.Boolean | Include each item's `files` and `expires_at`. Default is false, so the results leave them out unless you set `files=true`. Optional.
val type : kotlin.collections.List<kotlin.String> =  // kotlin.collections.List<kotlin.String> | Searches only these download types, `torrent`, `usenet` or `webdl`. Repeat it for several types. Optional.
val cached : kotlin.Boolean = true // kotlin.Boolean | Shows only cached (true) or only uncached (false) downloads. Optional.
val tag : kotlin.collections.List<kotlin.String> =  // kotlin.collections.List<kotlin.String> | Shows only downloads with at least one of these tags, ignoring case. Repeat it for several tags. Optional.
try {
    val result : SearchDownloadsResponse = apiInstance.searchDownloads(query, offset, limit, files, type, cached, tag)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DownloadsApi#searchDownloads")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DownloadsApi#searchDownloads")
    e.printStackTrace()
}
```

### Parameters
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **query** | **kotlin.String**| The words to find in the download&#39;s name or in one of its file names, ignoring case. Every word must appear. 1 to 200 characters and at most 10 words. Required. | |
| **offset** | **kotlin.Long**| Determines how many matching items to skip. Default is 0. Optional. | [optional] [default to 0L] |
| **limit** | **kotlin.Long**| Determines the number of items to receive per request. Default is 1000. Optional. | [optional] [default to 1000L] |
| **files** | **kotlin.Boolean**| Include each item&#39;s &#x60;files&#x60; and &#x60;expires_at&#x60;. Default is false, so the results leave them out unless you set &#x60;files&#x3D;true&#x60;. Optional. | [optional] [default to false] |
| **type** | [**kotlin.collections.List&lt;kotlin.String&gt;**](kotlin.String.md)| Searches only these download types, &#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;. Repeat it for several types. Optional. | [optional] [enum: torrent, usenet, webdl] |
| **cached** | **kotlin.Boolean**| Shows only cached (true) or only uncached (false) downloads. Optional. | [optional] |
| **tag** | [**kotlin.collections.List&lt;kotlin.String&gt;**](kotlin.String.md)| Shows only downloads with at least one of these tags, ignoring case. Repeat it for several tags. Optional. | [optional] |

### Return type

[**SearchDownloadsResponse**](SearchDownloadsResponse.md)

### Authorization


Configure ApiKey statically:
```kotlin
ApiClient.accessToken = ""
```
Configure ApiKey dynamically:
```kotlin
apiInstance.accessTokenProvider = { "" }
```

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

