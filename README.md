# hanana-ios-assets

Hanana iOS 앱(비공개 `dokdo2013/hanana-ios`)에 넣을 자산 카탈로그를 GitHub macOS 러너에서 `Assets.car`로 컴파일하는 공개 도우미 레포입니다.

- 맥미니 Xcode는 시뮬레이터 런타임이 없어 `actool`이 실패합니다(시뮬레이터 설치 금지).
- 비공개 레포의 호스티드 러너는 결제 문제로 돌지 않아, 공개 레포에서 컴파일합니다.
- 들어 있는 것은 이미 공개된 자산뿐입니다: 하나 마크 앱 아이콘(`hana-ui` 공개 SVG에서 만든 PNG)과 `hana-ui`의 `UIIcons.xcassets`·`BrandIcons.xcassets`.

산출물(`assets-car` 아티팩트):

- `app/Assets.car`, `app/assetcatalog_generated_info.plist`: 앱 아이콘
- `HanaUI_HanaUIIcons.bundle/Assets.car`
- `HanaUI_HanaUIBrandIcons.bundle/Assets.car`
- `xcode-version.txt`, `hana-ui-ref.txt`

`hanana-ios`의 `scripts/fetch_assets.sh`가 최신 성공 실행의 아티팩트를 받아 `Resources/Prebuilt`에 넣고, `scripts/package_ipa.sh`가 서명 전에 앱과 Hana UI 번들에 넣습니다.
