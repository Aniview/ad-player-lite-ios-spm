# Tag Basics

## What is a Tag?

Tag is a factory used to create controllers.

## Creating a Tag

Tag can be created by using `AdPlayer` global object:

```swift
let tag = AdPlayer.getTag(
    pubId: pubId,
    tagId: tagId,
    // custom macros sent with the ad requests of every player from this tag;
    // override system Ref1 params with the same key (system value is kept as <KEY>_DET)
    // * since 1.13.0
    macros: [
        "AV_APPNAME": "My Awesome Application",
        "AV_APPSTOREURL": "https://apps.apple.com/app/id000000000"
    ],
    // publisher app domain: player base URL, sent with ad requests (default "aniview.com")
    // * since 1.16.0
    domain: "my.organization.com"
)
```

> Tags are cached by `tagId`: calling `getTag` again returns the first tag with its original `macros` and `domain`.
> `tag.macros` can be changed later; it affects players loaded afterwards.
