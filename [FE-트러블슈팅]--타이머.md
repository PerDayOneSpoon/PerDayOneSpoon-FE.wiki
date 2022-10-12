### 문제 상황
- 타이머 이벤트가 발생하는 컴포넌트에서만 실행
- 다른 페이지로 이동해도 타이머가 진행될 수 있도록 만들기
<br>

### 문제 파악
- 컴포넌트에 작성하였으니 해당 컴포넌트에서만 실행되는 것이 당연한 결과
- 타이머를 중앙에서 관리할 수 있도록 만들기
<br>

### 접근 방식
#### 각각의 타이머를 local storage로 관리하여 값을 변경해주기
- recoil persist를 사용해 하나의 습관마다 local storage에 저장되어 있다.
- 이는 goals-info라는 key에(github코드에는 goals 라는 이름의 key) 객체 형태로 각 타이머 시간의 정보를 넣었다.
- 로컬 스토리지에 저장된 각 객체를 꺼내서 setItem으로 값을 변경해주고 싶었으나 그 값을 get하고 set으로 다시 객체를 설정해주는 로직이 복잡하고 여러 번 시도해도 잘 바뀌지 않아 setItem으로 새로운 값을 설정해줬다.
- setInterval() 을 사용해 로컬스토리지의 currentTime을 1씩 증가시켜주었고 새로운 키 값을 준 goals${id} 와 비교하여 같으면 clearInterval()을 실행해주었으나 동작하지 않았다.
<br>

<img width="700px" alt="image" src="https://user-images.githubusercontent.com/84265783/195259687-134813ce-446f-498a-a9bc-89302bf89e3a.png">
<br>
<img width="700px" alt="image" src="https://user-images.githubusercontent.com/84265783/195259831-8ea516cf-4668-413a-9b5c-343830775946.png">
<br>
<img width="700px" alt="image" src="https://user-images.githubusercontent.com/84265783/195259946-473f6acb-207b-405b-9c54-54fe769a72b5.png">
<br>

#### 중앙에서 처리할 수 있도록 라우터 컴포넌트에서 이벤트를 처리하기
- 타이머를 시작하는 handleStartClick 이벤트를 props로 전달하여 실행한다.
- 해당 방법으로 타이머를 실행 시, 전역에서 문제 없이 잘 돌아가는 것을 파악했으나 이벤트를 많은 컴포넌트를 거쳐 전달해야 하기 때문에 props drilling이 발생한다.
- 라우터 페이지에서 api호출로 인해 로그인 시에는 문제가 발생하지 않지만 로그아웃을 하면 로그인 페이지부터 권한이 없기 때문에 접근할 수 없는 문제가 발생했다.
<br>
<img width="700px" alt="image" src="https://user-images.githubusercontent.com/84265783/195260304-66377557-2df0-4f57-a785-dc6cf00ddccd.png">
<br>
<img width="700px" alt="image" src="https://user-images.githubusercontent.com/84265783/195260301-854571e2-5471-45a9-90c5-8d6d76abab3d.png">
<br>
<br>


### 결론
- 타이머로 일주일 정도의 시간을 쏟았으나 해결하지 못했고, 처리해야 할 다른 작업들이 남았기 때문에 이것만 붙잡고 있을 순 없었다.
- 사용자가 타이머 시작하는 버튼을 클릭 시 모달로 다른 페이지 이동 시 멈추는 것을 알린다.
- 추후 지속적인 트러블슈팅을 통해 전역으로 타이머가 실행될 수 있도록 개선한다.