### 들어가기 앞서...
간단히 차이만 알아보자면
- 선형 회기: 값 예측 ex)주식 예측, 배추값 예측..
- 선형 분류: 개와 고양이 분류 (판단의 문제)

### 개념 flow
선형 회기(linear regression) vs 다중 선형 회기(multivariable linear regression) vs 선형 분류(linear classification) vs 다양한 선형 분류(multiclass linear classification)

```js
H(x) = XW
H(x) = wx + b
```
이게 뭘까 ?   
#### - H는 예측값 -> 우리가 **알아내야 하는 값**  
_이를 이용해 x에 대한 결과값을 예측할 수 있다. (이걸 구하는 방법은 조금 나중에....)_  
#### - X는 데이터값. 각 column이 feature 하나임.
_문제에서 X를 알려준다._  
#### - W는 가중치 -> 우리가 구해야 하는 값  
#### - b는 bias -> 우리가 구해야 하는 값  
위랑 아래의 식은 동일함.  
위는 X랑 W가 matrix일 때, 아래는 간단한 벡터일 때임.


