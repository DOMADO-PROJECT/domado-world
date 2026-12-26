# 저작권과 외부 자산 고지

DOMADO의 제품 기획, 정보 구조, 월드 구성, 상호작용·게임 시스템, 소스 코드, README와 설명 문서의 편집 구성에 대한 권리는 © 2026 DO-MADO가 보유합니다.<br>
<br>

이 저장소는 별도의 오픈소스 라이선스를 부여하지 않습니다.<br>
파일을 열람할 수 있다는 사실이 복제·재배포·상업 이용을 허가한다는 뜻은 아닙니다.<br>
<br>

## ▎픽셀 아트

DOMADO 게임 화면의 픽셀 원화는 [Cute Fantasy by Kenmi](https://kenmi-art.itch.io/cute-fantasy-rpg)를 구매해 해당 라이선스 범위에서 사용했습니다.<br>
<br>

박건호의 작업 범위는 원본 스프라이트의 선별, crop, 재색상, 회전·반전, 합성, 오토타일, 깊이·좌표·동선·충돌·상호작용 설계와 최종 월드 구성입니다.<br>
픽셀 원화를 모두 직접 그리지는 않았습니다.<br>
<br>

`assets/`에는 완성된 게임 화면을 평면으로 찍어 줄인 이미지, 소개용 일러스트, 설계 그림을 담았습니다.<br>
표지(`assets/cover/`)는 공개된 마을 화면을 참고해 imagegen으로 만든 24방향 픽셀 일러스트 중 22방향을 순서대로 보여 줍니다.<br>
멈춰 있을 때는 같은 마을의 정면을 담은 정적 참고 이미지를 보여 줍니다.<br>
장면(`assets/scenes/`)은 실제 화면을 찍어 모은 것입니다.<br>
설계 그림(`assets/diagrams/`)은 실제 화면에서 자른 조각과 텍스트, 도형으로 구성했습니다.<br>
어느 그림에도 원본 스프라이트나 타일셋 파일을 담지 않습니다.<br>
<br>

이 이미지와 문서를 공개한다고 해서 원본 자산의 추출·재배포까지 허가하는 것은 아닙니다.<br>
<br>

## ▎배경음악

원본 음원 파일은 이 저장소에 포함하지 않습니다.<br>

| 게임 용도 | 곡·저작자 | 라이선스 |
| --- | --- | --- |
| 시작 화면 | `Where Time Stands Still` · Juhani Junkala | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| 마을 | `Childhood Friends` · Juhani Junkala | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| 전투 | `Encounter With The Witches` · Juhani Junkala | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| 포트폴리오 | `Minimal Techno Ambient` · Musinova | [Pixabay Content License](https://pixabay.com/service/license-summary/) |

Juhani Junkala의 원본 출처는 저자가 배포한 JRPG Music Pack의 `INFO.txt`와 [juhanijunkala.com](https://juhanijunkala.com/)입니다.<br>
Musinova 곡은 [Pixabay 공식 곡 페이지](https://pixabay.com/music/ambient-minimal-techno-ambient-483372/)에서 확인했습니다.<br>
<br>

게임에 적용하면서 구간을 편집하고 OGG/WebM/MP3로 재인코딩했으며 장면별 음량도 보정했습니다.<br>
재생 시점과 교차 전환은 별도로 설계했습니다.<br>
음악을 직접 작곡하지는 않았습니다.<br>
<br>

## ▎효과음

외부 샘플은 모두 CC0 1.0 출처를 확인한 뒤 효과음에 사용했습니다.<br>
UI blip과 포트폴리오 전환음 일부는 Web Audio oscillator로 코드에서 합성했습니다.<br>
원본 음원 파일은 이 저장소에 포함하지 않습니다.<br>

- 검 휘두르기: artisticdude, [RPG Sound Pack](https://opengameart.org/content/rpg-sound-pack)
- 사다리: MalMan35, [ladder.wav](https://freesound.org/people/MalMan35/sounds/344196/)
- 풀 발걸음: OwlStorm / Owlish Media, [Grassy Footsteps](https://freesound.org/people/OwlStorm/packs/9344/)
- 흙 발걸음: qubodup, [Fantozzi's Footsteps](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone)
- 근접·충격 효과: [Kenney RPG Audio](https://kenney.nl/assets/rpg-audio), [Kenney Impact Sounds](https://kenney.nl/assets/impact-sounds)
- 활: Ali_6868, [Bow Release](https://freesound.org/people/Ali_6868/sounds/384915/)
- 마법·검 피격·슬라임: qubodup, [Magic Spell](https://freesound.org/people/qubodup/sounds/442774/), [Sword Hit](https://freesound.org/people/qubodup/sounds/442769/), [Slime Squish](https://freesound.org/people/qubodup/sounds/442772/)
- 폭발: colorsCrimsonTears, [Explode - RPG 1](https://freesound.org/people/colorsCrimsonTears/sounds/641899/)

박건호의 작업 범위는 출처와 이용 범위 확인, 음원 선별, 구간 편집·재인코딩, 지형·행동별 매핑, Web Audio buffer 재사용과 BGM 수명 주기 설계입니다.<br>
<br>

## ▎글꼴

게임 화면과 이 저장소의 그림에 쓴 글꼴은 [SIL Open Font License 1.1](https://openfontlicense.org)을 따릅니다.<br>

- 본문과 제목: [Galmuri](https://github.com/quiple/galmuri) · © 2019–2025 Lee Minseo
- 작은 영어 글자: [Silkscreen](https://github.com/googlefonts/silkscreen) · © 2001 The Silkscreen Project Authors

첫 화면에서는 필요한 글자만 남긴 파일을 만들어 씁니다.<br>
<br>

## ▎문의

권리 관련 문의: [dopaking777@gmail.com](mailto:dopaking777@gmail.com)
