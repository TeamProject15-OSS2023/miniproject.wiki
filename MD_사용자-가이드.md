<html>
<img src= "https://cdn.pixabay.com/photo/2018/09/17/18/07/manual-3684460_640.jpg">
</html>

## 🛒 상품을 추가하는 함수 [void addProduct(Cart cart[], int *count)]
<html>
<img src = "https://github.com/TeamProject15-OSS2023/miniproject/blob/main/picture/oss_miniproject_1.jpg?raw=true">
</html>

- 상품을 추가 함수
- 상품의 이름, 가격, 구역, 할인율을 입력하여 상품을 추가한다.

## 🛒 상품을 조회하는 함수 [void displayProducts(Cart cart[], int count);]
<html>
<img src = "https://github.com/TeamProject15-OSS2023/miniproject/blob/main/picture/oss_miniproject_2.jpg?raw=true">
</html>

- 상품 추가 함수를 통해 추가한 모든 상품의 정보를 보여준다.
- 상품의 번호와 상품의 이름, 가격, 구역, 할인율, 할인이 적용된 금액을 보여줌

## 🛒 상품의 정보를 수정하는 함수 [void updateProduct(Cart cart[], int count)]
<html>
<img src = "https://github.com/TeamProject15-OSS2023/miniproject/blob/main/picture/oss_miniproject_3.jpg?raw=true">
</html>

- 상품의 이름 입력을 통해 상품의 가격, 구역, 할인율 수정

## 🛒 상품의 정보를 삭제하는 함수 [void deleteProduct(Cart cart[], int *count)]
<html>
<img src = "https://github.com/TeamProject15-OSS2023/miniproject/blob/main/picture/oss_miniproject_4.jpg?raw=true">
</html>

- 상품의 상품명 입력을 통해 상품의 모든 정보를 삭제

## 📄 상품의 정보를 파일에 저장하는 함수 [void saveCartToFile(Cart cart[], int count, char *filename)]
<html>
<img src = "https://github.com/TeamProject15-OSS2023/miniproject/blob/main/picture/oss_miniproject_5.jpg?raw=true">
</html>

- 카트에 담겨진 모든 상품의 정보를 파일에 저장

## 📄 상품의 정보를 저장한 파일을 불러오는 함수 [void loadCartFromFile(Cart cart[], int *count, char *filename)]
<html>
<img src = "https://github.com/TeamProject15-OSS2023/miniproject/blob/main/picture/oss_miniproject_6.jpg?raw=true">
</html>

- 파일에 저장한 모든 정보를 다시 불러오는 함수

## 🖨 특정 구역에 있는 모든 상품의 정보를 출력하는 함수 [void searchByArea(Cart cart[], int count, char *searchArea)]
<html>
<img src = "https://github.com/TeamProject15-OSS2023/miniproject/blob/main/picture/oss_miniproject_7.jpg?raw=true">
</html>

- 상품의 구역 입력을 통해 그 구역에 있는 모든 상품 정보를 출력

## 🖨 상품의 가격 정보를 출력하는 함수 [void searchByName(Cart cart[], int count, char *product)]
<html>
<img src = "https://github.com/TeamProject15-OSS2023/miniproject/blob/main/picture/oss_miniproject_8.jpg?raw=true">
</html>

- 상품명 입력을 통해 상품명 , 가격, 할인이 적용된 가격 출력

## 🧮 모든 상품의 총 금액을 계산해주는 함수 [int calculateTotalPrice(Cart cart[], int count)]
<html>
<img src = "https://github.com/TeamProject15-OSS2023/miniproject/blob/main/picture/oss_miniproject_9.jpg?raw=true">
</html>

- 입력되어진 모든 상품의 금액을 계산하고 금액을 보여줌

## ⏹ 프로그램 종료
<html>
<img src = "https://github.com/TeamProject15-OSS2023/miniproject/blob/main/picture/oss_miniproject_10.jpg?raw=true">
</html>

- 프로그램 종료