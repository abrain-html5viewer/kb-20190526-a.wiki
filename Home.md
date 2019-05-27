#### 20190513-1. Viewer 화면에서 Double Click시 발생되는 Popup 이미지에 대한 수정
   - Max 1280x768로 rescaling(비율에 맞게)

#### 20190513-2. List View Popup에서 Double Click시 다음 동작을 Optional하게 설정할 수 있는 API
   - Thumbnail List View 화면으로 전환(Default)
   - Popup 이미지 창 호출

#### 20190513-3. Toolbar [Delete] 기능 복원 및 전체 삭제시 경고 Popup 발생
   - 전체 삭제 기능을 제공하지 않는 차원에서 제공
   - 해당 Popup 발생시 Event 또는 Promise.then() 호출 필요 (성공 또는 실패 여부가 제공 되어야 함.)

#### 20190513-4. 전체 선택 버튼 제거
   - List View Popup 및 Thumbnail List View

#### 20190513-5. 출력시 다음 정보를 Event 또는 Promise.then()으로 제공
   - 출력 페이지 수
   - 각 페이지별 Masking 여부
