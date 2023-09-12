## Object 수정

**위치**: `Component/Command/Cursor.ts`

### 기능 설명:

1. **Draggable 속성 조절**:
   - 이 기능을 통해 객체의 `draggable` 속성을 조절할 수 있습니다. 
   - 커서 이벤트가 활성화되어 있을 때, 객체의 `draggable` 속성은 `true`로 설정됩니다. 이는 사용자가 해당 객체를 드래그 할 수 있음을 의미합니다.
   - 반면, 커서 이벤트가 비활성화되어 있을 때는 `draggable` 속성을 `false`로 설정하여 드래그 기능을 비활성화합니다.

2. **Mouse 이벤트 등록**:
   - `mousedown`: 이 이벤트는 마우스 버튼을 클릭했을 때 해당 클릭이 배경을 클릭했는지, 오브젝트를 클릭했는지 판단합니다.
   - `mousemove`: 이 이벤트는 mousedown 이벤트가 오브젝트를 클릭했을때만 발생합니다, Cursor.ts에 정의되어 있는 selectionRectangle 오브젝트의 크기를 변화시킵니다..
   - `mouseup`: 마우스 버튼을 놓았을 때 발생하는 이벤트입니다 selectionRectangle 내부에 어떤 object가 들어있는지 판단하고 해당 object를 konvaState.transfomer 에 추가합니다.

각 이벤트에 따른 동작이나 반응은 해당 `Cursor.ts` 파일 내에서 정의하고 처리하게 됩니다.
![code1](https://github.com/tomatoM4to/Canvas-Compiler/assets/106623315/45b01d18-aa07-491b-bbd8-3667f5214a2d)

다중 셀렉팅
선택 영역과 교차하는 모양 찾기:

선택 영역의 경계 상자를 가져옵니다 (getClientRect()).
선택 영역과 교차하는 모든 'rect' 모양을 필터링합니다. Konva.Util.haveIntersection 함수를 사용하여 교차 여부를 확인합니다.
Transformer에 노드 할당:konvaState.transfomer.nodes(selected);를 사용하여 선택된 모양들을 transformer에 연결합니다. 이를 통해 사용자가 선택한 모양들을 변형할 수 있게 됩니다.
UI 업데이트:

canvasEditorUi.stageEditor와 canvasEditorUi.shapeEditor는 UI 요소를 참조하는 것으로 보입니다.
만약 stageEditor가 존재하면, "cc-canvas-compiler-display-none" 클래스를 제거하여 해당 요소를 표시합니다.
만약 shapeEditor가 존재하면, "cc-canvas-compiler-display-none" 클래스를 추가하여 해당 요소를 숨깁니다.
Component/Command/Cursor.ts 에 정의되어 있습니다.