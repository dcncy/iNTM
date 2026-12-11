# Third-Party Licenses

iNTM uses the following software and data. Each component remains governed by its own license; iNTM’s proprietary license does not replace those terms.

## Current components

| Component | Author / Provider | License |
| --- | --- | --- |
| [GRDB.swift](https://github.com/groue/GRDB.swift), distributed through the [iNTM fork](https://github.com/dcncy/GRDB.swift) | Gwendal Roué and contributors | [MIT](https://github.com/groue/GRDB.swift/blob/master/LICENSE) |
| [SQLCipher](https://www.zetetic.net/sqlcipher/), used by the encrypted database framework | Zetetic LLC and contributors | [BSD-style license](https://github.com/sqlcipher/sqlcipher/blob/master/LICENSE.md) |
| [Factory](https://github.com/hmlongco/Factory) | Michael Long | [MIT](https://github.com/hmlongco/Factory/blob/main/LICENSE) |
| [ZIPFoundation](https://github.com/weichsel/ZIPFoundation) | Thomas Zoechling | [MIT](https://github.com/weichsel/ZIPFoundation/blob/main/LICENSE) |
| [MaxMindDBSwift](https://github.com/SunboyGo/MaxMindDBSwift) | SunboyGo | MIT, declared in its README |
| [libmaxminddb](https://github.com/maxmind/libmaxminddb), included by MaxMindDBSwift | MaxMind, Inc. and contributors | [Apache 2.0](https://github.com/maxmind/libmaxminddb/blob/main/LICENSE) |
| [DB-IP Lite](https://db-ip.com/db/lite.php) | DB-IP | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Public Suffix List](https://publicsuffix.org/list/), used to group domains | Public Suffix List contributors | [MPL 2.0](https://mozilla.org/MPL/2.0/) |

IP geolocation data is provided by [DB-IP](https://db-ip.com). iNTM bundles Country Lite and ASN Lite databases and supports downloading and updating City Lite. IP geolocation is approximate.

MaxMindDBSwift declares MIT in its [pinned README](https://github.com/SunboyGo/MaxMindDBSwift/blob/67d5bd125d2d1b9a1ba906cbe9bf2918bd0d03be/README.md#license), but that revision does not include the referenced LICENSE file. Its bundled libmaxminddb has its own license, listed above.

## Earlier versions

Earlier iNTM versions also used the components below. Their notices remain here for those versions.

| Component | Author / Provider | License |
| --- | --- | --- |
| [SwiftUI-Introspect](https://github.com/siteline/SwiftUI-Introspect) | Siteline | [MIT](https://opensource.org/license/mit) |
| [swift-log](https://github.com/apple/swift-log) | Apple Inc. and the Swift project authors | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| [swift-collections](https://github.com/apple/swift-collections) | Apple Inc. and the Swift project authors | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| [SwiftGlass](https://github.com/1998code/SwiftGlass) | MING | [MIT](https://opensource.org/license/mit) |

Retain the applicable copyright, license, and attribution notices when redistributing any components or data under their respective terms.
