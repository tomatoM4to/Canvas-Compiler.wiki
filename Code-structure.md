# 프로젝트 구조

## public

- 이 폴더 내에는 크롭 확장 프로그램의 기초 설정 파일인 `mainfast.json`이 있습니다.
- 또한 `Canvas Compiler`의 대표 이미지도 포함하고 있습니다.

## src/app

- `content.ts`와 `background.ts`가 정의되어 있습니다.
  - **content.ts**: 사용자에게 직접 보여지는 템플릿과 이벤트가 정의되어 있습니다.
  - **background.ts**: 특정 웹사이트에 `content.ts`를 주입하는 코드가 포함되어 있습니다. 이 곳에서 이전 그래픽 데이터의 save 및 reload 기능을 추가 예정입니다.

## src/components

- `content.ts`에서 사용할 UI 요소와 이벤트가 정의되어 있습니다.

## src/components/command

- 프로젝트는 command 패턴을 사용하여, 해당 부분은 이 폴더에 작성되었습니다.

## src/global

- 전역적으로 사용하는 객체가 정의되어 있습니다.

## src/styles & src/template

- `content.ts`가 주입하는 HTML과 그 HTML에 적용되는 스타일이 정의되어 있습니다.
