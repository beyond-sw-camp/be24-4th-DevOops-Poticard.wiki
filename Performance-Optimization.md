# 🚀 부하 테스트 및 성능 개선 과정

본 페이지는 서비스의 가용성 및 응답 속도 향상을 위해 진행한 **부하 테스트 및 성능 개선 과정**을 기록합니다. 

---

## 📊 테스트 데이터 정보 및 테스트 환경
테스트의 객관성을 위해 고정된 대용량 더미 데이터를 기반으로 진행하였습니다.

* **Common Dataset**
    * **User**: 1,000명
    * **ChatRoom**: 15,000개 (User당 15개)
    * **ChatMessage**: 750,000개 (방당 50개)
* **Infrastructure**: Ubuntu(22.04), MariaDB, nGrinder, Jaeger, Grafana

---

## 🔍 Case 1. 채팅방 목록 조회
> **핵심 이슈**: 목록 조회 시 방마다 안 읽은 메시지를 카운트하는 과정에서 N+1 문제 발생 및 전체 데이터 로드로 인한 시스템 부하.

<details open>
<summary>📂 테스트 상세 결과 및 지표 보기</summary>

### 1. 부하 테스트 설정
* **Vuser**: 120 (Agent: 2 / Process: 2 / Thread: 30)
* **Duration**: 5 min

### 2. 단계별 개선 지표
| 지표 | 개선 전 (Legacy) | 1차 개선 (Slice 페이징) | 2차 개선 (조회 최적화) |
| :--- | :---: | :---: | :---: |
| **nGrinder TPS** | **14.4** | **37.0** | **58.1** |
| **MTT (Avg Time)** | **8,301.4 ms** | **3,247.1 ms** | **2,064.7 ms** |
| **Jaeger Spans** | **252** | **96** | **52 (Optimized)** |
| **Peak CPU (Sys)** | **81.9%** | **77.1%** | **74.8%** |

### 3. 단계별 주요 개선 코드

#### ❌ 개선 전 (Legacy)
```java
@GetMapping("/test/list")
public ResponseEntity testList(@RequestParam(name = "testUserIdx") Long testUserIdx) {
    // 모든 리스트를 한 번에 조회하여 메모리/DB 부하 발생
    List<ChatRoomDto.ListRes> chatRoomList = chatRoomService.list(testUserIdx);
    return ResponseEntity.ok().body(BaseResponse.success(chatRoomList));
}
```

✅ 1차 개선 (Slice 페이징 도입)
```java
@GetMapping("/test/list")
public ResponseEntity testList(
           @RequestParam(name = "testUserIdx") Long testUserIdx,
           @PageableDefault(size = 10, sort = "createdAt", direction = Sort.Direction.DESC) Pageable pageable) {
       // Slice를 적용하여 데이터 조회 범위 제한
       Slice<ChatRoomDto.ListRes> responses = chatRoomService.list(testUserIdx, pageable);
       return ResponseEntity.ok(BaseResponse.success(responses));
}
```

✅ 2차 개선 (Fetch Join & Batch Size)
```java
// Chat Room Repository: @EntityGraph로 User 정보 N+1 해결
@EntityGraph(attributePaths = {"hostUser", "guestUser"})
Slice<ChatRoom> findAllByHostUserIdxOrGuestUserIdx(Long hostUserIdx, Long guestUserIdx, Pageable pageable);

// Chat Message Repository: 쿼리 IN절 최적화
@Query("SELECT m.chatRoom.idx as roomIdx, COUNT(m) as count " +
            "FROM ChatMessage m " +
            "WHERE m.chatRoom.idx IN :roomIds " +
            "AND m.user.idx != :userIdx " +
            "AND m.isRead = false " +
            "GROUP BY m.chatRoom.idx")
    List<ChatMessageDto.UnreadCount> countUnreadByRoomIds(@Param("roomIds") List<Long> roomIds, @Param("userIdx") Long userIdx);

// Entity: @BatchSize로 메시지 조회
@BatchSize(size = 100)
@OneToMany(mappedBy = "chatRoom", ...)
private List<ChatMessage> messages;
```


### 4. 기술적 분석
* 쿼리 최적화: Jaeger 분석 결과, 요청당 Span 수가 252개에서 52개로 약 80% 감소하며 쿼리 병목을 제거함.

* 처리량 상승: TPS가 14.4에서 58.1로 약 4배 향상되었으며, 평균 응답 시간을 8초대에서 2초대로 단축.

* 자원 활용: 시스템 CPU 사용량이 안정적으로 유지되는 가운데 처리량(TPS)이 상승한 것은, 기존의 지연 부하가 실제 서비스 처리 부하로 효율적으로 전환되었음을 증명함.

### 🖼️ 관련 지표 스크린샷

#### A. nGrinder 테스트 결과 (TPS/MTT 비교)
* **[개선 전]**: MTT 8.3s, TPS 14.4
  ![nGrinder_Case1_Legacy](https://github.com/user-attachments/assets/e6375f32-4b5c-4026-b597-aa5d072a15b6)
* **[1차 개선]**: MTT 3.2s, TPS 37.0
  ![nGrinder_Case1_1st](https://github.com/user-attachments/assets/006dc7dc-1d16-441a-ad5f-78d70184ef0d)
* **[2차 개선]**: MTT 2.0s, TPS 58.1
  ![nGrinder_Case1_2nd](https://github.com/user-attachments/assets/9e7fffc9-a5fa-4006-982d-d95d885b7a71)

#### B. Jaeger Trace 분석 (Spans 감소 확인)
* **[개선 전]**: 252 Spans, 7.75s 지연 / 한계 지점으로 인한 오류 발생
  ![Jaeger_Case1_Legacy](https://github.com/user-attachments/assets/0995241e-d9c9-4677-952b-207223282c99)
* **[1차 개선]**: 96 Spans, 3.05s 지연
  ![Jaeger_Case1_1st](https://github.com/user-attachments/assets/cf038b39-cb4e-4877-8d3f-f755357c0a6b)
* **[2차 개선]**: 52 Spans, 1.62s 지연
  ![Jaeger_Case1_2nd](https://github.com/user-attachments/assets/8714cb47-afa4-49c0-b41e-23967bbc8b1a)

#### C. Monitoring (Process CPU Usage)
* **[개선 전]**: Mean 50.9%
  ![Grafana_Case1_Legacy](https://github.com/user-attachments/assets/2a82b018-6a40-47e0-b57a-b19bfc4222d5)
* **[1차 개선]**: Mean 48.9%
  ![Grafana_Case1_1st](https://github.com/user-attachments/assets/1a35503d-fcb4-4db7-b372-f181403f91ae)
* **[2차 개선]**: Mean 50.1%
  ![Grafana_Case1_2nd](https://github.com/user-attachments/assets/2aad44aa-6400-48be-9579-c90cbe62e5a6)

### 💡 Case 1 종합 분석

* 자원 효율성 극대화: 최적화 후에도 Process CPU Usage가 50%대로 유지되었지만 TPS는 14.4에서 58.1로 약 403% 향상되었음.

* 병목 지점 해소: Jaeger 분석 결과의 Span 수가 **80% 감소(252 → 52)**한 것을 근거로 N+1 쿼리로 인한 DB I/O 대기 시간이 실제 비즈니스 로직 처리 시간으로 성공적으로 전환되었음을 의미함.


</details>

---

## 🔍 Case 2. 메시지 이력 조회
> **핵심 이슈**: 특정 채팅방의 메시지 전체(약 50개+) 로드로 인한 메모리 과부하 및 응답 지연 발생. Vuser 증가 시 내부 타임아웃 징후 포착.

<details open>
<summary>📂 Case 2 상세 결과 및 최적화 코드 보기</summary>

### 1. 부하 테스트 설정
* **Vuser**: 240 (고부하 환경)
* **Duration**: 5 min

### 2. 단계별 개선 결과
보내주신 스크린샷의 실제 수치를 반영한 결과표입니다.

| 지표 | 개선 전 (Legacy) | 1차 개선 (Slice 페이징) |
| :--- | :---: | :---: |
| **nGrinder TPS** | **29.2** | **70.7 (▲142%)** |
| **MTT (Avg Time)** | **8,106.0 ms** | **3,376.9 ms (▼58%)** |
| **Jaeger Spans** | **117** | **57 (Optimized)** |
| **Jaeger Avg Time** | **6.8s** | **3.6s** |
| **CPU Usage** | **Peak 52.0%** | **Peak 50.7%** |

### 3. 단계별 주요 개선 코드

#### ❌ 개선 전 (Legacy)
* **문제점**: 페이징 미적용으로 인한 전체 메시지 조회 및 메모리 과부하. N+1 쿼리 발생.
```java
// Controller: 전체 리스트 조회
@GetMapping("/{roomIdx}/messages/test")
public ResponseEntity getMessagesTest(
            @PathVariable Long roomIdx,
            @RequestParam Long testUserIdx) { 
        chatMessageService.markMessagesAsRead(roomIdx, testUserIdx);
        chatMessageService.sendReadReceipt(roomIdx);
        // 전체 메시지 조회
        List<ChatMessageDto.Res> messages = chatMessageService.messages(roomIdx);
        return ResponseEntity.ok(BaseResponse.success(messages));
}
```

#### ✅ 1차 개선 (Slice 페이징 도입)
* **해결**: Slice 페이징 및 기본 정렬/사이즈 설정을 통한 자원 사용 효율화.

```java
// Controller: Pageable 및 Slice 적용
@GetMapping("/{roomIdx}/messages/test")
public ResponseEntity getMessages(
            @PathVariable Long roomIdx,
            @RequestParam Long testUserIdx,
            // Paging처리 (size=20)
            @PageableDefault(size = 20, sort = "createdAt", direction = Sort.Direction.DESC) Pageable pageable) {

        chatMessageService.markMessagesAsRead(roomIdx, testUserIdx);
        chatMessageService.sendReadReceipt(roomIdx);
        // List -> Slice로 전환
        Slice<ChatMessageDto.Res> messages = chatMessageService.getMessagesPage(roomIdx, pageable);
        return ResponseEntity.ok(BaseResponse.success(messages));
    }
```

### 4. 기술적 분석
* 메모리 및 쿼리 최적화: 코드 상에서 List를 Slice로 변경하고 size=20을 설정함으로써, Jaeger 분석 결과 Span 수가 117개에서 57개로 약 51% 감소하며 자원 사용 효율을 극대화했습니다.

* 가용성 확보: Vuser 240의 고부하 상황에서도 MTT를 8초대에서 3초대로 단축하여 시스템 마비를 방지하고, TPS를 29.2에서 70.7로 약 2.4배 향상시켰습니다.


### 🖼️ 관련 지표 스크린샷
A. nGrinder 테스트 결과 (TPS/MTT 비교)
* **[개선 전]**: MTT 8.1s, TPS 29.2
  ![nGrinder_Case1_Legacy](https://github.com/user-attachments/assets/e48738be-02a2-43c4-a257-24de3366c552)
* **[1차 개선]**: MTT 3.3s, TPS 70.7
  ![nGrinder_Case1_1st](https://github.com/user-attachments/assets/4c7966ae-a0a4-4433-bd9f-1a9e01bbd288)

B. Jaeger Trace 분석 (Spans 감소 확인)
* **[개선 전]**: 117 Spans, 6.8s 지연
  ![Jaeger_Case1_Legacy](https://github.com/user-attachments/assets/a0a50d10-4042-4a58-8521-c2159f1b4cd2)
* **[1차 개선]**: 57 Spans, 3.6s 지연
  ![Jaeger_Case1_1st](https://github.com/user-attachments/assets/edda3461-2a86-46d8-a308-f78d10211513)

C. Monitoring (Process CPU Usage)
* **[개선 전]**: Mean 44.3%
  ![Grafana_Case1_Legacy](https://github.com/user-attachments/assets/8b7e047a-587e-416c-a90b-de4c45024d8d)
* **[1차 개선]**: Mean 42.5%
  ![Grafana_Case1_1st](https://github.com/user-attachments/assets/8d2b8178-0608-4e66-9b26-414ab4371cb0)

### 💡 Case 2 종합 분석

* 응답 지연 및 타임아웃 해결: 개선 전 8초에 달하던 MTT를 3.3초로 약 58% 단축하여, 고부하 상황에서 발생하던 잠재적 타임아웃 에러와 사용자 이탈 요인을 원천 차단함.

* 처리량 및 가용성 확보: TPS가 29.2에서 70.7로 약 142% 상승하였으며, 이는 동일 자원 대비 더 많은 동시 접속자를 수용할 수 있는 가용성을 확보했음을 나타냄.
</details>

---

## 💡 최종 결론
성능 최적화를 통해 고부하 상황에서도 **시스템 가용성을 확보**하였으며, 특히 N+1 문제 해결과 적절한 페이징 전략이 응답 속도 및 자원 효율성에 결정적인 영향을 미침을 데이터로 증명하였습니다.