# 에펨코리아 광고 차단 필터 (아이폰용 브레이브)

아이폰용 브레이브(Brave)에서 모바일 에펨코리아(m.fmkorea.com)의 광고와 광고 자리의 빈칸을 없애는 필터입니다.

## 사용법

브레이브 설정 → Shields 및 프라이버시(Shields & Privacy) → 콘텐츠 필터링(Content Filtering) → **URL로 필터 추가(Add Filter By URL)** 에 아래 두 주소를 하나씩 추가합니다.

1. 이 필터

```
https://raw.githubusercontent.com/the-lazynyang/fmkorea-brave-ios-filter/main/filter.txt
```

2. 함께 쓰는 한국어 필터 ([filterslists-KO-brave](https://github.com/KW1J/filterslists-KO-brave))

```
https://raw.githubusercontent.com/KW1J/filterslists-KO-brave/main/dist/filterslists-KO-brave.txt
```

추가한 뒤 에펨코리아 탭을 닫았다가 새로 엽니다.

## 확인한 환경

2026년 12월 23일, 아이폰용 브레이브에서 위 한국어 필터와 함께 썼을 때 작동을 확인했습니다. 당시에는 이 규칙을 커스텀 필터(Custom Filters)에 직접 붙여넣어 확인했습니다. 에펨코리아가 광고 방식을 바꾸면 다시 광고가 보일 수 있습니다.

## 원본에서 바꾼 점

- 규칙은 [애드가드 갤러리 필터](https://github.com/hooray804/adguard-gallery-filter)의 에펨코리아 규칙에서 가져왔습니다.
- 아이폰용 브레이브는 `:`로 시작하는 숨김 규칙을 무시합니다. 그래서 `*:is(.bd_lst_wrp, .grayWidgetStyle_content_Wrapper) > script + div:has(> p)` 규칙을 둘로 나눴습니다.
- 브레이브가 읽지 못하는 예외 규칙(`#@$?#`)을 `#@#…:remove()` 형식으로 바꿨습니다.

## 라이선스

원본과 같은 Apache License 2.0입니다. 원본 저작권은 [Zziniswell](https://github.com/Zziniswell/Adguard-gallery-filter)과 [hooray804](https://github.com/hooray804/adguard-gallery-filter), 각 기여자에게 있습니다.
