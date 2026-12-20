# VZLineageOS

LG 폰에 LineageOS 를 설치하고, 순정으로 되돌리는 윈도우 프로그램입니다. 화면이 시키는 대로 단추만 누르면 됩니다.

LineageOS 공식 프로그램이 아닙니다.

## 되는 폰

| 폰 | 모델 | 시험 |
|---|---|---|
| V50S | LM-V510N | 설치 · 순정 복구 확인 |
| V35 | LM-V350N | 설치 · 순정 복구 확인 |
| G7 · G7+ | LM-G710N | 설치 · 순정 복구 확인 |
| V40 | LM-V409N | 기계가 없어 시험 못 함 |

국내판만 됩니다.

## 하는 일

- LineageOS 설치 (폰 자료가 모두 지워집니다)
- 순정으로 되돌리기, 부트로더 잠그기 (폰 자료가 모두 지워집니다)
- 구글 플레이 설치
- 루팅, 루팅 해제

## 쓰는 법

1. [Releases](../../releases) 에서 `VZLineageOS_portable.zip` 을 받아 풉니다.
2. `VZLineageOS.exe` 를 누릅니다. 설치할 것은 없습니다.
3. 폰을 케이블로 꽂고 화면을 따라 합니다.

윈도우 10 · 11 에서 돌아갑니다. 파이썬을 따로 깔 필요가 없습니다.

LineageOS, 구글 앱, 순정 펌웨어(KDZ), 파이어호스 같은 파일은 이 프로그램에 들어 있지 않습니다. 프로그램이 받는 곳을 알려 주면 직접 받아서 고릅니다.

## 알아 둘 것

- 폰이 고장 날 수 있고, 그 책임은 쓰는 사람에게 있습니다. 수리나 보상은 없습니다.
- 작업 중에는 케이블을 빼지 마세요.
- V50S 는 LineageOS 에서 지문이 동작하지 않습니다.
- KT 유심은 LTE 로 다 됩니다. 다만 유심을 옮겨 꽂은 뒤 몇 시간 동안 문자와 받는 전화가 안 된 적이 있습니다. 그럴 때는 3G 로 바꿔 쓰세요. V50S 는 KT 에서 늘 3G 로 써야 합니다.
- LG U+ 유심은 시험하지 못했습니다.
- 은행 · 결제 앱 일부가 안 될 수 있습니다.

## 같이 쓰는 것

- [Unlock845](https://github.com/log1cs/Unlock845) (받아서 고르는 파일)
- [payload-dumper-go](https://github.com/ssut/payload-dumper-go) (Apache 2.0, `scripts/tools` 에 들어 있음)
- [MindTheGapps](https://github.com/MindTheGapps), [Magisk](https://github.com/topjohnwu/Magisk), [LineageOS](https://lineageos.org)

## 버그 · 의견 · 내 폰도 되게 해 주세요

프로그램의 「버그 · 의견 보내기」 단추를 누르면 보내는 곳이 열립니다.

## 저작권

© 2026 ViewZen. 모든 권리는 만든 사람에게 있습니다. 이 프로그램과 그 안의 스크립트를 허락 없이 복제 · 수정 · 재배포할 수 없습니다. 받아서 자기 폰에 쓰는 것은 자유입니다.
