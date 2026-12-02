# 한자 획순 사전

한자를 넣으면 한 획씩 써서 보여 주는 웹 사전입니다. 병음, 한국 음, 영어 뜻으로 찾을 수 있고, 한자 사진을 올려서 찾을 수도 있습니다.

## 사용한 데이터와 라이브러리

- 획순·자형 데이터: [Make Me a Hanzi](https://github.com/skishore/makemeahanzi)의 `graphics.txt`. Arphic Public License를 따릅니다([licenses/ARPHIC-PUBLIC-LICENSE.txt](licenses/ARPHIC-PUBLIC-LICENSE.txt)).
- 병음·뜻·부수: Make Me a Hanzi의 `dictionary.txt`. LGPL v3를 따릅니다([licenses/LGPL-3.0.txt](licenses/LGPL-3.0.txt)).
- 한국 음, 간체/번체 대응, 사용 빈도: [Unicode Unihan Database](https://www.unicode.org/charts/unihan.html)
- 획순 애니메이션: [Hanzi Writer](https://hanziwriter.org) (MIT)
- 사진 속 글자 인식: [Tesseract.js](https://github.com/naptha/tesseract.js) (Apache-2.0)

`data/` 폴더의 파일은 위 데이터를 이 사이트에서 쓰기 좋게 변환한 것입니다. 자세한 출처는 [licenses/COPYING-makemeahanzi.txt](licenses/COPYING-makemeahanzi.txt)를 보세요.
