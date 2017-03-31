# Pongift 정산 알고리즘 정리

#### 1. AppAdjustments Table field 정보
* serviceId: 서비스 ID
* calculationId: 정산 정보 ID
* transferAt: 입금일
* state: 정산 상태 (정산 대상, 정산 승인(처리), 정산 완료)
* count: 판매(사용) 횟수
* totalMoney: 총 판매(사용) 금액
* cancelMoney: 구매 취소 금액
* refundMoney: 환불 금액
* chargeMoney: 수수료
* 정산기준액, VAT, 입금(지급)액은 위 값들을 가지고 계산한다

#### 2. AppAdjustments Table 복합 unique field
* serviceId(서비스 ID), calculationId(정산 정보 ID), transferAt(입금일), vatType(VAT)
* 위 네가지 field 값을 복합키로 관리된다

#### 3. AppAdjustments Table 값이 변하는 경우
* 정산기준이 판매인 상품공급사 서비스의 상품이 구매, 구매취소, 환불된 경우
* 정산기준이 판매인 서비스에서 상품이 구매, 구매취소, 환불된 경우
* 정산기준이 사용인 상품공급사 서비스의 상품이 사용된 경우
* 정산기준이 사용인 서비스에서 판매된 상품이 사용된 경우

#### 4. 입금일 계산 알고리즘
* 현재 정산정보(AppCalculation)과 거래 시각(now)을 가지고 계산한다

* 정산주기가 월 1회인 경우


```javascript
var now = new Date();
var transferAt = '';
var transferYear = '';
var transferMonth = '';
if (calculation.startDay <= now.getDate()) { // startDay 이후 일 경우
   if (now.getMonth() < 11) {
       transferYear = now.getFullYear();
       transferMonth = now.getMonth() + 2;
   } else {
       transferYear = now.getFullYear() + 1;
       transferMonth = now.getMonth() - 10;
   }
} else { // startDay 이전 일 경우
   transferYear = now.getFullYear();
   transferMonth = now.getMonth() + 1;
}
transferAt = '' + transferYear + '-' + transferMonth + '-' + calculation.startDay;
transferAt = new Date(transferAt);
transferAt.setTime(transferAt.getTime() + (24*60*60*1000*(calculation.transferDay - 1)));
transferAt.setTime(transferAt.getTime() - STD.app.timeZone - (transferAt.getTimezoneOffset() * 60 * 1000));
```

* 정산주기가 월 2회인 경우

```javascript
var now = new Date();
var transferAt = '';
var transferYear = '';
var transferMonth = '';
if (now.getDate <= 15) { // 1~15일일 경우
   transferYear = now.getFullYear();
   transferMonth = now.getMonth() + 1;
   transferAt = '' + transferYear + '-' + transferMonth + '-16';
   transferAt.setTime(transferAt.getTime() + (24*60*60*1000*(calculation.transferDay - 1)));
} else { // 16~말일일 경우
   if (now.getMonth() < 11) {
       transferYear = now.getFullYear();
       transferMonth = now.getMonth() + 2;
   } else {
       transferYear = now.getFullYear() + 1;
       transferMonth = now.getMonth() - 10;
   }
   transferAt = '' + transferYear + '-' + transferMonth + '-1';
   transferAt.setTime(transferAt.getTime() + (24*60*60*1000*(calculation.transferDay - 1)));
}
transferAt.setTime(transferAt.getTime() - STD.app.timeZone - (transferAt.getTimezoneOffset() * 60 * 1000));
```

#### 5. 정산 기준액 계산법

```javascript
function returnCalculationMoney (adjustment) {
   if (adjustment) {
       if (adjustment.service.type == vm.SERVICE.typeSupply) { // 상품공급사인 경우
           if (adjustment.vatType == vm.PRODUCT_INFO.vatTypeSeparate) { // VAT 별도인 경우
               return adjustment.totalMoney - adjustment.cancelMoney - adjustment.refundMoney;
           } else if (adjustment.vatType == vm.PRODUCT_INFO.vatTypeInclude) { // VAT 포함인 경우
               return adjustment.totalMoney - adjustment.cancelMoney - adjustment.refundMoney;
           } else {
               return false;
           }
       } else if (adjustment.service.type == vm.SERVICE.typeDistribution) { // 유통대행사인 경우
           if (adjustment.vatType == vm.PRODUCT_INFO.vatTypeSeparate) { // VAT 별도인 경우
               return adjustment.totalMoney - adjustment.cancelMoney - adjustment.refundMoney;
           } else if (adjustment.vatType == vm.PRODUCT_INFO.vatTypeInclude) { // VAT 포함인 경우
               return adjustment.totalMoney - adjustment.cancelMoney - adjustment.refundMoney;
           } else {
               return false;
           }
       } else {
           return false;
       }
   } else {
       return false;
   }
}
```

#### 6. 입금(지급)액 계산법
```javascript
function returnTransferMoney (adjustment) {
   if (adjustment) {
       if (adjustment.service.type == vm.SERVICE.typeSupply) { // 상품공급사인 경우
           if (adjustment.vatType == vm.PRODUCT_INFO.vatTypeSeparate) { // VAT 별도인 경우
               return adjustment.totalMoney - adjustment.cancelMoney - adjustment.refundMoney - Math.floor(adjustment.chargeMoney * 11 / 10);
           } else if (adjustment.vatType == vm.PRODUCT_INFO.vatTypeInclude) { // VAT 포함인 경우
               return adjustment.totalMoney - adjustment.cancelMoney - adjustment.refundMoney - adjustment.chargeMoney;
           } else {
               return false;
           }
       } else if (adjustment.service.type == vm.SERVICE.typeDistribution) { // 유통대행사인 경우
           if (adjustment.vatType == vm.PRODUCT_INFO.vatTypeSeparate) { // VAT 별도인 경우
               return Math.floor(adjustment.chargeMoney * 11 / 10);
           } else if (adjustment.vatType == vm.PRODUCT_INFO.vatTypeInclude) { // VAT 포함인 경우
               return adjustment.chargeMoney;
           } else {
               return false;
           }
       } else {
           return false;
       }
   } else {
       return false;
   }
}
```