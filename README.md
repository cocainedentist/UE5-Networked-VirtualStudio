# UE5 Networked Virtual Studio
 
언리얼 엔진 5.7로 만든 실시간 가상 방송 스튜디오입니다.
벽에 있는 스위치 하나로 스튜디오 조명 여러 개를 한 번에 바꿀 수 있고, 서버와 클라이언트가 같은 조명 상태를 보도록 네트워크 동기화를 구현했습니다.
 


https://github.com/user-attachments/assets/67203cd3-3aa2-46f3-a0d1-0a99105c1a59



## 개요
 
| 항목 | 내용 |
| --- | --- |
| 엔진 | Unreal Engine 5.7 |
| 구현 방식 | Blueprint |
| 네트워크 | Listen Server / Client |
| 인원 | 1인 |
 
## 조작
 
| 입력 | 동작 |
| --- | --- |
| WASD | 이동 |
| Mouse | 시점 |
| Space | 점프 |
| E | 스위치 상호작용 |
 
## 구현 내용
 
### 조명 일괄 제어
 
- 스위치(`BP_Switch`)는 이벤트 디스패처 `ToggleSpotLight`를 가지고 있고, 상호작용하면 이 디스패처를 호출합니다.
- 스튜디오 조명(`BP_SpotLight`)마다 연결할 스위치를 지정해 두고, BeginPlay에서 그 스위치의 디스패처에 바인딩합니다.
- 스위치 쪽은 조명이 몇 개 있는지 몰라도 되기 때문에 조명을 추가하거나 빼도 스위치를 고칠 필요가 없습니다.
- 스위치를 누를 때마다 조명 모드(`SwitchMode`) 값이 바뀌고, 모드별로 조명의 밝기와 색을 다르게 적용합니다.
 
### 네트워크 동기화
 
- `SwitchMode`를 RepNotify 변수로 만들어 서버에서 바뀐 값이 모든 클라이언트에 복제되게 했습니다.
- 실제 조명 변경은 `OnRep_SwitchMode`에서 처리합니다. 그래서 누가 스위치를 눌러도 모든 접속자가 같은 조명 상태를 보고, 나중에 들어온 클라이언트도 현재 상태를 그대로 받습니다.
 
### 상호작용
 
- 상호작용 대상은 인터페이스 `BPI_Interact`로 통일했습니다.
- 플레이어는 카메라 정면으로 라인 트레이스를 쏘고, 맞은 액터가 `BPI_Interact`를 구현하고 있으면 `Interact`를 호출합니다. 캐스팅 없이 어떤 오브젝트든 같은 방식으로 상호작용할 수 있습니다.
- 입력은 Enhanced Input(`IA_Interact`)으로 받습니다.
 
## 폴더 구조
 
```
Content
├── Blueprints
│   ├── BP_Switch          # 조명 스위치
│   ├── BP_SpotLight       # 스위치에 연결되는 스튜디오 조명
│   └── Frameworks         # GameMode
├── BroadcastStudio
│   ├── Interface          # BPI_Interact
│   └── Maps               # Showcase (메인 맵)
├── FirstPerson            # 플레이어 캐릭터, 컨트롤러
└── Input                  # Enhanced Input 액션과 매핑
```
 
## 실행 방법
 
1. 언리얼 엔진 5.7 설치
2. 레포 클론
```bash
git clone https://github.com/cocainedentist/UE5-Networked-VirtualStudio.git
```
3. `Studio1.uproject` 실행 후 `Content/BroadcastStudio/Maps/Showcase` 맵 열기
4. 플레이 버튼 옆 메뉴에서 **Number of Players**를 2 이상, **Net Mode**를 `Play As Listen Server`로 설정
5. 플레이 후 한쪽 창에서 스위치를 누르면 다른 창의 조명도 같이 바뀌는 걸 확인할 수 있습니다.
 
## 사용한 에셋
 
- 방송 스튜디오 환경 (`BroadcastStudio`): 출처 기입
- 조명 스위치 모델: Fab "3 Gang Lightswitch"
- 플레이어 캐릭터: Unreal Engine First Person 템플릿
 
