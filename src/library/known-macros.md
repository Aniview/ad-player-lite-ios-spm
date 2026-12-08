# Known Macros

The SDK sends these macros with every ad request automatically.
Passing the same key in `macros` (see [Creating a Tag](tag-basics.md#creating-a-tag)) overrides the value;
the SDK value is still sent as `<KEY>_DET`. Any other key is added to the ad request as is.

> Override privacy and ID macros only if you know the ad server expects it.

| Macro | Value set by the SDK |
|---|---|
| **App** | |
| `AV_APPNAME` | App name |
| `AV_APPSTOREURL` | App Store URL passed to `AdPlayer.initSDK(storeUrl:)` |
| `AV_APPPKGNAME` | Numeric App Store ID from the store URL |
| `AV_URL` | Numeric App Store ID from the store URL |
| `AV_APPVERS` | App version |
| `AV_DETDOMAIN` | Tag `domain`, or "aniview.com" |
| **Privacy** | |
| `AV_GDPR` | `1` if GDPR applies, else `0` |
| `AV_CONSENT` | TCF consent string (`IABTCF_TCString`) |
| `AV_GPP` | GPP string (`IABGPP_HDR_GppString`) |
| `AV_GPP_SID` | GPP section IDs (`IABGPP_GppSID`) |
| `AV_CCPA` | US privacy string (`IABUSPrivacy_String`) |
| `AV_ATTS` | App Tracking Transparency status: `0`–`3` |
| **Identifiers** | |
| `AV_IDFA` | Advertising identifier (when tracking is authorized) |
| `AV_IDFV` | Identifier for vendor |
| `AV_IFA_TYPE` | Type of the advertising identifier |
| `AV_UUID` | SDK installation ID |
| **Device** | |
| `AV_RTB_DEVICE_TYPE` | `4` iPhone, `5` iPad |
| `AV_DEVICE_MAKE` | Device manufacturer |
| `AV_MODEL` | Device model |
| `AV_DEVICE_WIDTH` / `AV_DEVICE_HEIGHT` | Screen size |
| `AV_DEVICE_PPI` | Screen pixel density |
| `AV_DEVICE_PRATIO` | Screen pixel ratio |
| `AV_CARRIER` | Mobile carrier name |
| `AV_CONNECTIONTYPE` | Network connection type |
| `AV_LATITUDE` / `AV_LONGITUDE` | Device location |
| **SDK** | |
| `AV_DISPLAYMANAGER` | `Aniview` |
| `AV_DISPLAYMANAGERVER` | SDK version |
| `d39` | SDK version |
| `d41` | SDK installation ID |
| `d43` | Player JS API version |
| `d47` | `1` if Low Power Mode is on, else `0` |
| `d50` | Session ID |

Empty values are not sent.

*Overriding is available since 1.13.0.*
