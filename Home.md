Welcome to the bit-Java wiki!


---
## Group By 절
- 그룹으로 묶어주는 역할
- 집계 함수 (Aggregate Function)와 함께 사용
- 효율적인 데이터 그룹화 (Grouping)

![](https://images.velog.io/images/98kimjh/post/30f331fe-9142-4986-982d-6ea827540d01/image.png)


> ### `count(*)` vs `count(column)`
- `count(*)` : **`null`을 포함**하여 모든 **행**의 개수
- `count(column)` : 해당 열의 **`null`을 제외**한 값의 개수

## Having 절
- Where와 비슷한 개념으로 조건을 제한하지만, **집계 함수**에 대해서 **조건**을 제한
- Having절은 꼭 **Group by절 다음**에 나와야함 (순서 중요)


![집계함수](https://images.velog.io/images/98kimjh/post/81c535c0-5c99-41a3-adf0-e8cf1fb3e5ec/image.png)


## Rollup
- 총합 또는 중간 합계가 필요할 경우 사용
- GROUP BY절과 함께 WITH ROLLUP문 사용
- 분류별로 합계 및 그 총합 구하기

![](https://images.velog.io/images/98kimjh/post/2aa596ad-b7ce-4816-ae28-548671507696/image.png)