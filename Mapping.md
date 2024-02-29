Using the Rhythm.Drop.Umbraco.Mapping package content can be mapped to Rhythm.Drop.Models using `UmbracoMapper` and `MapperContext`. Through the use of extension methods and map definitions that build upon these systems.

Currently this is supported for;

- Components
- Links

## Components

### Map definitions

 - `ComponentCollectionMapDefinition<TSource>` will map the source type into a `IComponent[]`
 - `ComponentMapDefinition<TSource>` will map the source type into a `IComponent?`
 - `BlockItemComponentMapDefinition<TSource>` will map a `BlockGridItem<TSource>` or `BlockListItem<TSource>` to a `IComponent?`

Both types come with an overload that allows the developer to provide a different output type that inherits from `IComponent`. For example if you have a `WidgetComponent` or `HeaderComponent` specific to your web app. This could be used here to ensure the output type is a specific one instead of the generic `IComponent`.

### Extension methods

Methods for both `UmbracoMapper` and `MapperContext` will handle various scenarios like;

 - Map a `BlockListModel` to a collection of `IComponent` via MapComponents
 - Map a `BlockGridModel` to a collection of `IComponent` via MapComponents
 - Map a `IPublishedContent` to a collection of `IComponent` via MapComponents
 - Map a `BlockGridModel` to a `IComponent` via MapComponent
 - Map a `IPublishedElement` to a `IComponent` via MapComponent
 - Map the first item in a `BlockListModel` to a `IComponent` via MapComponent

All these types come with an overload that allows the developer to provide a different output type that inherits from `IComponent`. This works in tandem with the map definition overload.

```csharp
mapperContent.MapComponent<HeaderComponent>(myHeaderContent);
```

## Subcomponents

### Map definitions

 - `SubcomponentMapDefinition<TSource>` will map the source type into a `ISubcomponent?`
 - `BlockItemSubcomponentMapDefinition<TSource>` will map a `BlockGridItem<TSource>` or `BlockListItem<TSource>` to a `ISubcomponent?`

This type come with an overload that allows the developer to provide a different output type that inherits from `ISubcomponent`.

### Extension methods

Methods for both `UmbracoMapper` and `MapperContext` will handle various scenarios like;

 - Map a `BlockListModel` to a collection of `ISubcomponent` via MapSubcomponents
 - Map a `IPublishedElement` to a `ISubcomponent` via MapSubcomponent
 - Map the first item in a `BlockListModel` to a `ISubcomponent` via MapSubcomponent

All these types come with an overload that allows the developer to provide a different output type that inherits from `ISubcomponent`. This works in tandem with the map definition overload.

## Links

### Map definitions

 - `LinkMapDefinition<TSource>` will map the source type into a `ILink?`
 - `BlockItemLinkMapDefinition<TSource>` will map a `BlockGridItem<TSource>` or `BlockListItem<TSource>` to a `ILink?`

This type come with an overload that allows the developer to provide a different output type that inherits from `ILink`.

### Extension methods

Methods for both `UmbracoMapper` and `MapperContext` will handle various scenarios like;

 - Map a `BlockListModel` to a collection of `ILink` via MapLinks
 - Map a `IPublishedElement` to a `ILink` via MapLink
 - Map the first item in a `BlockListModel` to a `ILink` via MapLink

All these types come with an overload that allows the developer to provide a different output type that inherits from `ILink`. This works in tandem with the map definition overload.

## Images

### Map definitions

 - `ImageMapDefinition<TSource>` will map the source type into a `IImage?`
 - `BlockItemImageMapDefinition<TSource>` will map a `BlockGridItem<TSource>` or `BlockListItem<TSource>` to a `IImage?`

This type come with an overload that allows the developer to provide a different output type that inherits from `IImage`.

### Extension methods

Methods for both `UmbracoMapper` and `MapperContext` will handle various scenarios like;

 - Map a `BlockListModel` to a collection of `IImage` via MapImages
 - Map a `IPublishedImage` to a `IImage` via MapImage
 - Map the first item in a `BlockListModel` to a `IImage` via MapImage

All these types come with an overload that allows the developer to provide a different output type that inherits from `IImage`. This works in tandem with the map definition overload.

## Modals

### Map definitions

 - `ModalMapDefinition<TSource>` will map the source type into a `IModal?`
 - `BlockItemModalMapDefinition<TSource>` will map a `BlockGridItem<TSource>` or `BlockListItem<TSource>` to a `IModal?`

This type come with an overload that allows the developer to provide a different output type that inherits from `IModal`.

### Extension methods

Methods for both `UmbracoMapper` and `MapperContext` will handle various scenarios like;

 - Map a `BlockListModel` to a collection of `IModal` via MapModals
 - Map a `IPublishedModal` to a `IModal` via MapModal
 - Map the first item in a `BlockListModel` to a `IModal` via MapModal

All these types come with an overload that allows the developer to provide a different output type that inherits from `IModal`. This works in tandem with the map definition overload.
