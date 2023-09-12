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



## 다중 셀렉팅 기능

### 선택 영역 내에서 교차하는 모양 찾기 방법:

1. **선택 영역의 경계 상자 구하기**:
   - 사용자가 선택한 영역 내의 경계 상자 정보를 `getClientRect()` 함수를 통해 획득합니다. 이 함수는 선택 영역의 위치와 크기 정보를 반환합니다.

2. **'rect' 모양 필터링**:
   - 선택된 영역과 교차하는 모든 이름이 'rect'인 오브젝트를 식별합니다.
   - `Konva.Util.haveIntersection` 함수를 사용해 해당 영역과 각 'rect' 오브젝트의 교차 여부를 확인합니다. 만약 교차하는 'rect' 오브젝트 있다면, 이를 선택 목록에 추가합니다.

3. **Transformer에 노드 연결**:
   - `konvaState.transfomer.nodes(selected);` 코드를 사용하여, 선택된 'rect' 모양들을 transformer 객체에 할당합니다.
   - 이 과정을 통해 사용자는 선택된 모양들에 대한 변형(크기 변경, 회전 등)을 쉽게 수행할 수 있게 됩니다.

4. **UI 업데이트**:
   - UI는 선택된 영역 및 변형된 모양에 따라 즉시 업데이트되어야 합니다. 선택 및 변형이 완료된 후, 화면에 반영됩니다.

![code2](https://github.com/tomatoM4to/Canvas-Compiler/assets/106623315/4caaf41d-6cd3-4092-8e82-7a6278b675e4)


## 단일 셀렉팅 기능

### 클릭한 오브젝트를 통한 단일 객체 선택:

1. **클릭한 오브젝트 식별**:
   - 사용자가 클릭한 오브젝트를 식별합니다.
   
2. **Stage 및 Transformer 객체 여부 확인**:
   - 만약 사용자가 클릭한 오브젝트가 'stage'나 'transformer' 객체가 아니라면, 단일 객체가 클릭된 것으로 판단합니다.
   
3. **Transformer에 오브젝트 연결**:
   - 클릭한 단일 객체를 바로 `transformer` 객체에 연결합니다. 이를 통해 사용자는 선택된 객체에 대한 변형(크기 변경, 회전 등)을 쉽게 수행할 수 있게 됩니다.

![code3](https://github.com/tomatoM4to/Canvas-Compiler/assets/106623315/bafcdfbe-b5f3-4dcc-a4d4-eb673d3899c6)

