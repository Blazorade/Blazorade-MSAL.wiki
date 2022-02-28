# CreateRequestOptions Class

An options class for creating HTTP request objects using the [`BlazoradeRequestFactory`](BlazoradeRequestFactory) service.

## Properties

|Name|Type|Description|
|----|----|-----------|
|RequestUri|Uri||
|Scopes|IEnumerable&lt;string&gt;||
|Method|HttpMethod||
|LoginHint|string?||
|FallbackToDefaultLoginHint|bool||
|Prompt|[LoginPrompt?](LoginPrompt)||
