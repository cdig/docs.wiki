## Versioning

When you update something on S3 (using Transmit), you'll need to append a version number like this: `original-filename.1.png`, `original-file.2.png`, and so forth for each new revision you publish.

This is needed for caching-related reasons. All our stuff in S3 is aggressively cached, both in users' browsers and on content delivery servers around the world. So when you update something, we need to somehow to tell all those caches to use the new thing rather than the old thing. We could tell everything "Hey, this file has changed, dump your cache" — but that is super complex and it costs money every time we do it. The alternative is to just treat each new version as an entirely new asset, by giving it a new file name.

SVGA and cd-module do this for you when you run cdig deploy. Rails does it for me when I deploy the site. But Transmit doesn't do this automatically — so, we'll just have to do it ourselves.

The convention will be that you use a dot as a separator between the name and the version number. This doesn't cause any weirdness (only the last dot matters for the file extension), and it'll make it easier for me to write scripts that can work with versioned assets in bulk.

Existing assets are fine, but all future assets going up to S3 should adopt this pattern. And when you update something with a new version, you should delete the old version from S3.

* Things in `/short-lived/` do not need to be versions. That folder is only cached for 10 minutes (thus, *short-lived*).