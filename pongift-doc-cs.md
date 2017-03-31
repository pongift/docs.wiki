# PONGIFT CS log(csv) 및 알림(email, push)

## Overview
Third party (KCP, OMNITEL) 연동 중 TRANSACTION 처리되지 않는 부분에 대해 오류 로그를 남기고 e-mail 전송 및 JANDI push를 보낸다.
#### 1. KCP 연동용 결제 서버로부터 omnitel 상품 전송 요청이 왔으나 정보가 잘 못 된 경우
* 거래내역은 외부연동코드(externalCode)가 비어있어야 한다. (옴니텔 주문 번호가 저장될 필드)
* 거래상태(state)는 “purchase”이어야 한다
* 거래된 상품은 외부코드(omnitel GOODS_ID)를 갖고 있어야 한다
* 거래된 상품의 상품공급사 서비스는 외부 연동 업체(externalEnterprise)가 “omnitel”이어야 한다

| 파일설명 | 파일설명 |
|-|-|
| 경로 | /cs/incorrectProductInfo/ |
| 파일명 | {{MICRO TIME STAMP}}.csv |

| 내용설명 | 내용설명 |
|-|-|
| purchaseId | 거래 ID |
| serviceId | 거래된 상품의 상품공급사 서비스 ID |
| serviceName | 거래된 상품의 상품공급사 서비스명 |
| externalEnterprise | 외부 연동 업체 || “noData” |
| productId | 거래된 상품 ID |
| productName | 거래된 상품명 |
| productExternalCode | 거래된 상품 연동코드 || “noData” |
| purchaseCode | 거래 주문 번호 (Pongift에서 생성) |

#### 2. KCP 연동용 결제 서버로부터 omnitel 상품 전송 요청이 왔으나 거래내역이 존재하지 않는 경우
* Pongift 서버에서 KCP 서버로 요청하는 주문번호(purchaseCode)를 가진 거래내역이 존재해야 한다

| 파일설명 | 파일설명 |
|-|-|
| 경로 | /cs/nonexistentPurchaseInfo/ |
| 파일명 | {{MICRO TIME STAMP}}.csv |

| 내용설명 | 내용설명 |
|-|-|
| purchaseCode | 거래 주문 번호 (Pongift에서 생성) |

#### 3. KCP 연동용 결제 서버로부터 omnitel 상품 전송 요청이 왔으나 omnitel 주문 발송이 실패한 경우
* 옴니텔서버로부터 성공 응답이 와야한다. (RESULT_CODE: “00”)

| 파일설명 | 파일설명 |
|-|-|
| 경로 | /cs/omnitelSendFail/ |
| 파일명 | {{MICRO TIME STAMP}}.csv |

| 내용설명 | 내용설명 |
|-|-|
| purchaseId | 거래 ID |
| serviceId | 거래된 상품의 상품공급사 서비스 ID |
| serviceName | 거래된 상품의 상품공급사 서비스명 |
| externalEnterprise | 외부 연동 업체 || “noData” |
| productId | 거래된 상품 ID |
| productName | 거래된 상품명 |
| productExternalCode | 거래된 상품 연동코드 || “noData” |
| purchaseCode | 거래 주문 번호 (Pongift에서 생성) |
| message | omnitel로부터 온 응답 내용 |

#### 4. omnitel 서버로부터 주문 발송 성공 응답이 왔으나 이를 DB 업데이트에 실패한 경우
* omnitel 주문번호(omnitel에서 생성)와 쿠폰번호 업데이트에 성공해야 한다

| 파일설명 | 파일설명 |
|-|-|
| 경로 | /cs/omnitelSendPurchaseUpdateFail/ |
| 파일명 | {{MICRO TIME STAMP}}.csv |

| 내용설명 | 내용설명 |
|-|-|
| purchaseId | 거래 ID |
| message | error code || “noData” |
| ORDER_ID | 옴니텔 주문번호 |
| expiryAt | 쿠폰 유효기간 |
| BARCODE_NUM(n: 1~) | 쿠폰번호 |

#### 5. omnitel로 주문 전체 취소 요청에 성공한 후 KCP 결제 취소에 실패한 경우

| 파일설명 | 파일설명 |
|-|-|
| 경로 | /cs/omnitelAllCancelFail/ |
| 파일명 | {{MICRO TIME STAMP}}.csv |

| 내용설명 | 내용설명 |
|-|-|
| purchaseId | 거래 ID |
| message | 에러 메세지 || “noData” |

#### 6. omnitel 주문 전체 취소 성공 후 KCP 결제 취소도 성공하였으나 Pongift DB 업데이트에 실패한 경우

| 파일설명 | 파일설명 |
|-|-|
| 경로 | /cs/omnitelCancelPurchaseUpdateFail/ |
| 파일명 | {{MICRO TIME STAMP}}.csv |

| 내용 설명 | 내용 설명 |
|-|-|
| purchaseId | 거래 ID |
| message | error code || “noData” |

#### 7. omnitel로부터 상품 사용에 대한 요청이 온 경우
* omnitel은 10분마다 한 상품에 대해 총 10번, 사용에 대한 정보를 요청으로 알려준다
* 성공이나 중복요청에 대한 응답을 주면 그 다음부터 해당 상품에 대한 요청이 오지 않는다
* omnitel로의 응답을 파일로 작성한다. (omnitel 연동 규칙)
* 이 응답에 대한 내용은 오류가 아니기 떄문에 email전송 및 JANDI push 하지 않는다

| 파일설명 | 파일설명 |
|-|-|
| 경로 | /cs/thirdOmnitelResponse/ |
| 파일명 | thirdOmnitelResponse.csv |

| 내용설명 | 내용설명 |
|-|-|
| externalCode | 옴니텔 상품 쿠폰 번호 (BARCODE_NUM) |
| responseData | 응답 내용 |
| time | 파일 작성 시각 |