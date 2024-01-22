The **Rhythm.Drop.Umbraco.Builder** adds some helpful extension methods for when working with Umbraco content.

## Links

Link Builders now support the following extensions;

 - _WithUrl_ now supports `IPublishedContent` as an input
   - This is a shorthand for calling `IPublishedContent.Url()`
 - _AndLabel_ now supports `IHtmlEncodedString` as an input for richtext link labels
 - WithMediaUrl is similar to `WithUrl` but uses the `IPublishedContent.MediaUrl()` methods instead