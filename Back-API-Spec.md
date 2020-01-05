### 현 IP 주소 : http://54.180.123.81:8080/

---

### 서버 연결 테스트용

#### Request Structure
| Method | URL |
|:------:|:---:|
|  GET   | test|

#### Response Fields
| Name | Type | Description |
|:----:|:----:|:-----------:|
|   -  | String|   "server connected"   |

---

### 청소할 집 목록 가져오기 (도비 되기)

#### Request Structure
| Method | URL |
|:------:|:---:|
|  GET   | /orders |

#### Response Fields
| Name | Type | Description |
|:----:|:----:|:-----------:|
|   -  | List<OrderDetailDto> |  OrderDetailDto 구조는 다음 참고   |

#### `OrderDetailDto`
```
long orderId;
String homeAddress;
String requirements;
int price;
String cleaningTarget;
String roomPassword;
```

---

### 우리집 청소 의뢰하기 (집 올리기)

#### Request Structure
| Method | URL |
|:------:|:---:|
|  POST  | /orders/{naverId} |

#### Request Parameters
| Parameter | Description |
|:---------:|:-----------:|
| OrderDetailDto | 위에 언급된 필드 참고 |

---

### 도비의 기본 프로필 정보 가져오기 (정말 기본 정보만..)

#### Request Structure
| Method | URL |
|:------:|:---:|
|   GET  | /dobbys/{naverId} |

#### Response Fields
| Name | Type | Description |
|:----:|:----:|:-----------:|
|   -  | DobbyResponseDto | DobbyResponseDto 구조는 다음 참고 |

#### `DobbyResponseDto`
```
long id;
String name;
String profileFileName;
double averageRate;
```

---

### 도비의 리뷰 목록 가져오기

#### Request Structure
| Method | URL |
|:------:|:---:|
|   GET  | /dobbys/{naverId}/reviews |

#### Response Fields
| Name | Type | Description |
|:----:|:----:|:-----------:|
|   -  | List<String> | 리뷰 목록 |

---

### 나의 방 상태 확인 (청소 전/중/후)

#### Request Structure
| Method | URL |
|:------:|:---:|
|   GET  | /orders/{naverId} |

#### Response Fields
| Name | Type | Description |
|:----:|:----:|:-----------:|
|   -  | Integer | 0:청소 전, 1:청소 중, 2:청소 끝 |

---

### 도비의 청소지원 (청소할 집 선택)

#### Request Structure
| Method | URL |
|:------:|:---:|
|  POST  | /dobbys/{naverId}/orders/{orderId} |

---

### 나의 방 청소에 지원한 도비 목록 조회

#### Request Structure
| Method | URL |
|:------:|:---:|
|  GET   | /orders/{naverId}/dobbys |

#### Response Fields
| Name | Type | Description |
|:----:|:----:|:-----------:|
|   -  | List<DobbyResponseDto> | DobbyResponseDto 구조는 위에 이미 언급된 내용 참고 |

---

### 내 방을 청소할 도비 선택

#### Request Structure
| Method | URL |
|:------:|:---:|
|  POST  | /orders/{naverId}/dobbys/{dobbyId} |


<br><br><br><br><br>
---
```
### 제목

#### Request Structure
| Method | URL |
|:------:|:---:|
|    -   |  -  |

#### Request Parameters
| Parameter | Description |
|:---------:|:-----------:|
|     -     |      -      |

#### Response Fields
| Name | Type | Description |
|:----:|:----:|:-----------:|
|   -  |   -  |      -      |

```