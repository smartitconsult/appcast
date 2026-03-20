# Appcast

This repository hosts **appcast XML feeds** that power the in-app upgrade
notifications for our mobile applications.

When a new version of an app is released, the corresponding feed is updated here.
The app reads the feed on launch and prompts the user to upgrade if a newer version
is available.

---

## How it works

Each app has its own branch containing two feeds:

| File | Environment |
|---|---|
| `appcast.xml` | Production |
| `internal-testing/appcast.xml` | Internal testing |

The feeds follow the [Sparkle appcast format](https://sparkle-project.org/documentation/publishing/)
and are consumed by the [upgrader](https://pub.dev/packages/upgrader) Flutter package.

---

## Appcast format

```xml
<?xml version="1.0" encoding="utf-8"?>
<rss version="2.0" xmlns:sparkle="http://www.andymatuschak.org/xml-namespaces/sparkle">
  <channel>
    <title>App Name</title>
    <item>
      <title>Version X.X.X</title>
      <sparkle:shortVersionString>X.X.X</sparkle:shortVersionString>
      <sparkle:version>BUILD_NUMBER</sparkle:version>
      <description>Release notes</description>
      <pubDate>DAY, DD MON YYYY 00:00:00 +0000</pubDate>

      <!-- iOS -->
      <enclosure
        url="https://apps.apple.com/app/YOUR_APP"
        sparkle:version="BUILD_NUMBER"
        sparkle:shortVersionString="X.X.X"
        sparkle:os="ios"
        type="application/octet-stream" />

      <!-- Android -->
      <enclosure
        url="https://play.google.com/store/apps/details?id=YOUR_PACKAGE"
        sparkle:version="BUILD_NUMBER"
        sparkle:shortVersionString="X.X.X"
        sparkle:os="android"
        type="application/vnd.android.package-archive" />
    </item>
  </channel>
</rss>
