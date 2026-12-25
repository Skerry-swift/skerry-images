# skerry-images

Image encoding for [Skerry](https://github.com/Skerry-swift/skerry), the HTML-first web framework for Swift. Your site's build writes AVIF, WebP and JPEG versions of each image at the widths a page needs, using [libvips](https://www.libvips.org).

It has its own repository so that sites without images never need libvips.

## Install

You need Swift 6.4, and macOS 15 or Linux. Install libvips on macOS:

```bash
brew install vips
```

On Debian or Ubuntu, with the plugin that AVIF needs:

```bash
apt-get install -y --no-install-recommends libvips-dev libheif-plugin-aomenc
```

Add the package to your site's `Package.swift`, with the same minor version for both:

```swift
dependencies: [
    .package(url: "https://github.com/Skerry-swift/skerry.git", .upToNextMinor(from: "0.2.0")),
    .package(url: "https://github.com/Skerry-swift/skerry-images.git", .upToNextMinor(from: "0.2.0")),
],
```

Then add the product to your site's target:

```swift
.product(name: "SkerryImages", package: "skerry-images"),
```

If you use a local copy of Skerry instead, its folder must be named `skerry`. SwiftPM then uses it for this package too, and warns that it did.

## Use

```swift
import SkerryImages

var site = Site(...)
site.imageEncoder = .libvips
```

`SkerryImages` also exports `SkerryAssets`, which has `Image`. The [guide](https://github.com/Skerry-swift/skerry/blob/main/docs/README.md#images-and-fonts-phase-2) covers sizes, formats, quality and caching.

## Contributing

Run the tests with `swift test`. To test against your own copy of Skerry, run this first:

```bash
swift package edit skerry --path ../skerry
```

Please open issues in the [Skerry repository](https://github.com/Skerry-swift/skerry/issues), and report vulnerabilities [privately](https://github.com/Skerry-swift/skerry/security/advisories/new).

## License

[MIT](LICENSE)
