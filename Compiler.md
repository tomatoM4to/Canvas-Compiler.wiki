## JSON 데이터 자연어 생성

[위치 이동](https://github.com/tomatoM4to/Canvas-Compiler/blob/main/src/components/generate.ts)

`stage` 내에 위치한 모든 `rect` 객체들을 검색합니다. 사용자가 직접 정의한 객체의 경우, 그 객체의 위치 정보와 적용된 다양한 효과들을 수집합니다. 이후에 이 정보를 프롬프트에 저장하고, `chat gpt` 웹사이트의 해당 입력 폼에 추가합니다.