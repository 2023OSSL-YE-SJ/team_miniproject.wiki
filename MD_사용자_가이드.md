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
## 🥗메뉴를 추가하는 함수 int createProduct(Product *p);🥗
![image](https://github.com/2023OSSL-YE-SJ/team_miniproject/assets/131163879/c2b627b0-94ff-426f-90d8-38ba173f0fc1)
* 기존에 있는 메뉴가 아닌 새로운 메뉴를 추가하는 함수
* 메뉴가 속해있는 종류와, 가격, 칼로리 등의 정보도 함께 추가할 수 있다. 
* 새로운 메뉴가 만들어졌다면 언제든지 추가하세요!!
## 🥗 (제품 출력) 구매 목록을 확인할 수 있게 하는 함수 void readProduct(Product *p);🥗
![image](https://github.com/2023OSSL-YE-SJ/team_miniproject/assets/131163879/06598e18-052e-4b64-8759-49eec215ef51)
* 구매 목록을 출력하는 함수
* 총 구매한 상품의 개수와 가격까지도 출력하여준다.
* 한눈에 무엇을 선택했는지 보기 편리하다. 
## 🥗제품을 수정하는 함수 int updateProduct(Product *p);🥗
![image](https://github.com/2023OSSL-YE-SJ/team_miniproject/assets/131163879/233327f8-9d7a-4f0b-8b31-a4bdeb6a725d)
* 제품을 수정하는 함수
* 제품의 이름과 제품의 정보를 수정할 수 있다. 
## 🥗제품을 삭제하는 함수 int deleteProduct(Product *p[], int count);🥗
![image](https://github.com/2023OSSL-YE-SJ/team_miniproject/assets/131163879/2b2bc189-1b0d-465c-a682-fdd6680b5dc8)
* 제품을 삭제할 수 있는 함수
* 더 이상 판매하지 못하는 제품이 있을 때 삭제하세요!
* 인기가 없는 제품들은 삭제할 수 있습니다. 
## 🥗데이터를 파일에 저장하는 함수 void saveProduct(Product *p[], int count);  //데이터를 파일에 저장 하는 함수🥗
![image](https://github.com/2023OSSL-YE-SJ/team_miniproject/assets/131163879/bd6057a0-9f13-4e1f-94ff-88452b6be296)
* 데이터를 저장하는 함수
* 메뉴를 추가하거나 수정하거나 삭제할 때 변경 내용을 저장하는 함수
* 저장하기를 하지 않으면 변경 전의 상태가 유지되니 유의하시오. 
## 🥗int loadProduct(Product **p);               // 저장된 데이터를 불러오는 함수🥗
![image](https://github.com/2023OSSL-YE-SJ/team_miniproject/assets/131163879/92e0c706-4b64-493f-a438-9a974759c94c)
* 저장되어 있는 데이터를 불러오는 함수이다. 
## 🥗수정, 삭제 할 번호를 선택하는 함수 int selectDataNo(Product *p[], int count);🥗
![image](https://github.com/2023OSSL-YE-SJ/team_miniproject/assets/131163879/e1f60cb4-017b-435a-96de-a21ce11862f5)
![image](https://github.com/2023OSSL-YE-SJ/team_miniproject/assets/131163879/0fa72082-0c1d-4e8a-88b4-47bfcd515cb6)
* 수정/삭제할 메뉴의 번호를 선택할 수 있는 함수
* 원하는 메뉴만을 선택하여 수정하거나 삭제할 수 있습니다. 
## 🥗void listProduct(Product *p[], int count);  // 제품 리스트 출력🥗
![image](https://github.com/2023OSSL-YE-SJ/team_miniproject/assets/131163879/30b1085b-6dfc-4d0e-8bfa-c335b6ce4841)
* 현재 저장되어 있는 모든 제품의 리스트를 출력하여주는 함수
* 종류와 상관 없이 모든 메뉴의 상품들을 볼 수 있다. 
