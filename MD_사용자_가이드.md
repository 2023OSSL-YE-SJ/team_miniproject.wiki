![image](https://github.com/2023OSSL-YE-SJ/team_miniproject/assets/131163879/ba59d984-89c1-4a5c-ab95-2200a9c3c4da)

## 🥗 관리자/사용자 모드를 구분할 수 있는 함수 int selectMode();🥗
![image](https://github.com/2023OSSL-YE-SJ/team_miniproject/assets/131163879/70f0cf4f-16f5-454d-a2b4-510ec61c843b)
* 처음 접속하였을 때 관리자 모드인지 사용자 모드인지 선택할 수 있는 함수
## 🥗관리자용 메뉴 함수 int adminMenu();🥗
![image](https://github.com/2023OSSL-YE-SJ/team_miniproject/assets/131163879/3cf4a69d-fb68-4f32-9411-73a4aca92269)
* 처음으로 프로그램을 시작할 때 관리자 모드로 접속하였을 때 관리자용 메뉴얼만 출력되도록 도와주는 함수. 
* 직원이나 관계자만 이용해 주세요!!:)
## 🥗사용자용 메뉴 함수 int userMenu();🥗
![image](https://github.com/2023OSSL-YE-SJ/team_miniproject/assets/131163879/1212d58e-e714-4f5d-bb8b-09d503ba5d18)
* 처음으로 프로그램을 시작할 때 사용자용 메뉴얼만 출력되도록 도와주는 함수
* 주문하고 싶은 사람은 누구나 이용 가능합니다~
## 🥗메뉴 종류를 고르는 함수 int selectCategory();🥗
![image](https://github.com/2023OSSL-YE-SJ/team_miniproject/assets/131163879/5c23655a-88f7-495f-b616-ccffc84419d5)
* 메뉴의 종류를 고를 수 있는 함수
* 5가지의 종류중에 자신이 원하는 메뉴에 더 쉽게 접근할 수 있도록! 한다. 
## 🥗칼로리 입력을 받는 함수 int getCalorie();🥗
![image](https://github.com/2023OSSL-YE-SJ/team_miniproject/assets/131163879/41c336dc-dc70-40e8-baab-5dc1129bcc8d)
* 원하는 칼로리를 지정할 수 있는 함수
* 다이어트 중 힘든 칼로리 계산, 바로 도와드립니다. 
## 🥗선택한 음식의 종류와 칼로리에 따라 제품을 메뉴 목록에서 찾아 반환하는 함수 Product * selectProduct(Product *p[], int productMenu, int calorie); 🥗
![image](https://github.com/2023OSSL-YE-SJ/team_miniproject/assets/131163879/c439e5bf-07e1-4e0a-a497-0ee5dab93ac4)
* 원하는 칼로리 이하의 음식만을 출력하는 함수 
* 자신이 고른 메뉴에 한정되어
* 자신이 지정한 칼로리 이하의 음식을 출력하여 준다. 
* 원하는 칼로리를 지정하여주세요!





## 🥗int createProduct(Product *p);              // 제품을 추가하는 함수 => 메뉴 선택🥗
## 🥗void readProduct(Product *p);               // 하나의 제품 출력 함수 => 구매 목록 보기🥗
## 🥗int updateProduct(Product *p);              // 제품을 수정하는 함수 => 구매 목록 수정🥗
## 🥗int deleteProduct(Product *p[], int count); // 제품을 삭제하는 함수 => 구매 취소 [환불]🥗
## 🥗void saveProduct(Product *p[], int count);  //데이터를 파일에 저장 하는 함수🥗
## 🥗int loadProduct(Product **p);               // 저장된 데이터를 불러오는 함수🥗
## 🥗int selectDataNo(Product *p[], int count);  // 수정, 삭제 할 번호 선택하는 함수🥗
## 🥗void listProduct(Product *p[], int count);  // 제품 리스트 출력🥗
