#### int adminMenu();  // 관리자용 메뉴
#### int userMenu();   // 사용자용 메뉴
#### int selectMode(); // 관리자 모드인지 사용자 모드인지 입력받을 함수
#### int selectCategory(); //  메뉴 종류 고르는 함수 
#### int getCalorie(); // 칼로리 입력 받는 함수
#### Product * selectProduct(Product *p[], int productMenu, int calorie); // 사용자가 선택한 메뉴 종류와 칼로리 제한에 맞는 제품을 메뉴 목록에서 찾아 반환하는 함수
#### int createProduct(Product *p);              // 제품을 추가하는 함수 => 메뉴 선택
#### void readProduct(Product *p);               // 하나의 제품 출력 함수 => 구매 목록 보기
#### int updateProduct(Product *p);              // 제품을 수정하는 함수 => 구매 목록 수정
#### int deleteProduct(Product *p[], int count); // 제품을 삭제하는 함수 => 구매 취소 [환불]
#### void saveProduct(Product *p[], int count);  //데이터를 파일에 저장 하는 함수
#### int loadProduct(Product **p);               // 저장된 데이터를 불러오는 함수
#### int selectDataNo(Product *p[], int count);  // 수정, 삭제 할 번호 선택하는 함수
#### void listProduct(Product *p[], int count);  // 제품 리스트 출력
