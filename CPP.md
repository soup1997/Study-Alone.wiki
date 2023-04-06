# Namespace
namespace란 어떤 정의된 객체에 대해 어디에 소속되어있는지 지정해주는 것을 의미

```cpp
namespace header1 {
 int foo();
 void bar();
}

namespace header2 {
 int foo();
 void bar();

int main() {
 header1::foo();
 header2::foo();
}
```

```cpp
using namespace std;
```
위와 같이 어떠한 이름공간을 사용하겠다라고 선언하는 것은 권장되지 않음. `std::`를 직접 앞에 붙여 `std`의 namespace의 함수이다라고 명시해주는 것이 좋음

# Reference
C언어에서는 어떠한 변수를 가리키고 싶을 땐 반드시 포인터를 사용해야함. C++에서는 다른 변수나 상수를 가리키는 방법으로 참조자(reference)를 제공함.

```cpp
int main() {
 int a = 3;
 int& another_a = a;

 int arr[3] = {1, 2, 3};
 int(&ref)[3] = arr;
}
```
`another_a`는 `a`의 또다른 이름이라고 컴파일러에게 명시하는 것이다. 주의할 점은 레퍼런스가 한번 별명이 되면 절대로 다른 이의 별명이 될 수 없다. \
따라서 명시할 점은 **초기화와 동시에 참조자를 지정해줘야 한다**. 배열을 reference로 지정할 경우 `ref[0]`부터 `ref[2]`가 각각 `arr[0]`부터 `arr[2]`의 레퍼런스가 된다.

```cpp
int& function(int &a) {
 a = 5;
 return a;
}

int main() {
 int b = 2;
 int c = function(b);
 return 0;
}
```
`function(b)`를 실행한 시점에서 `a`는 `main`의 `b`를 참조하고 있게 된다. 따라서 `function`이 리턴한 참조자는 아직 살아있는 변수인 `b`를 계속 참조한다.\
레퍼런스를 리턴하게 된다면 레퍼런스가 참조하는 타입의 크기와 상관없이 딱 한번의 주소값 복사로 전달이 끝나게 된다.

# Dynamic Allocate
```cpp
int main() {
 int arr_size;

 std::cout << "array size : ";
 std::cin >> arr_size;

 int *list = new int[arr_size];

 delete[] list;
}
```
포인터 변수 `list`에 원하는 datatype의 size만큼 할당해주면 된다. 구조체를 동적할당 하는 예시를 살펴보자.

```cpp
typedef struct Animal {
 char name[30];
 int age;
 int health;
 int food;
 int clean;
} Animal;

int main() {
 int num;
 Animal *list[10];
 
 std::cin >> num;
 list[num] = new Animal;
}
```

# Class
```cpp
#include <iostream>

class Marine {
private:
	static int total_marine_num; // 모든 인스턴스가 공유하는 하나의 static 변수
	int hp;
	int coord_x, coord_y;
	bool is_dead;

	const int default_damage;

public:
	Marine();
	Marine(int x, int y);
	Marine(int x, int y, int default_damage);

	int attack();
	void be_attacked(int damage_earn);
	void move(int x, int y);

	void show_status();
	static void show_total_marine(); // 모든 인스턴스가 공유하는 하나의 static 함수

	~Marine();
};


// Static variable, method, initialization
int Marine::total_marine_num = 0;
void Marine::show_total_marine() {
	std::cout << "전체 마린 수: " << total_marine_num << std::endl;
}

// Initializer list
// 인스턴스 생성과 초기화를 동시에 수행
// reference 변수나, const 변수는 생성과 동시에 초기화가 수행되어야 함
// 따라서 초기화 리스트는 해당 변수들에 대해 특화된 방식이라 할 수 있다. 

Marine::Marine()
	: hp(50), coord_x(0), coord_y(0), default_damage(5), is_dead(false) {
	total_marine_num++;
}

Marine::Marine(int x, int y)
	: coord_x(x), coord_y(y), hp(50), default_damage(5), is_dead(false) {
	total_marine_num++;
}

Marine::Marine(int x, int y, int default_damage)
	: coord_x(x), coord_y(y), hp(50), default_damage(default_damage), is_dead(false) {
	total_marine_num++;
}

Marine::~Marine() {
	total_marine_num--;
}

void Marine::move(int x, int y) {
	coord_x = x;
	coord_y = y;
}

int Marine::attack() {
	return default_damage;
}

void Marine::be_attacked(int damage_earn) {
	hp -= damage_earn;
	if (hp < 0) is_dead = true;
}

void Marine::show_status() {
	std::cout << " *** Marine ***" << std::endl;
	std::cout << " Location : ( " << coord_x << " , " << coord_y << " ) ";
	std::cout << " HP : " << hp << std::endl;
	std::cout << " 현재 총 마린 수: " << total_marine_num << std::endl;
}

void create_marine() {
	Marine marine3(10, 10, 4);
	Marine::show_total_marine();
}

int main() {
	Marine marine1(2, 3, 5);
	Marine::show_total_marine(); // 어떠한 객체도 이 함수를 소유하고 있지 않기 때문에 (클래스)::(static 함수)로 접근

	Marine marine2(3, 5, 10);
	Marine::show_total_marine();

	create_marine();

	std::cout << std::endl << "마린 1이 마린 2를 공격 !" << std::endl;
	marine2.be_attacked(marine1.attack());

	marine1.show_status();
	marine2.show_status();
}
```
`private`: 객체 밖에서 인위적으로 접근 불가능, 객체 내부에서만 이용가능 변수, 메서드\
`public`: private의 특징과 정반대\
참고로 키워드 명시를 하지 않는다면 기본적으로 `private`으로 지정된다.

## Static Variable, Method in Class
static 멤버 변수의 경우, 클래스의 모든 객체들이 '공유'하는 변수로써 다로 존재하는 멤버 변수들과는 달리 모든 객체들이 '하나의' static멤버 변수를 사용하게 된다. \
모든 전역 및 static 변수들은 정의와 동시에 값이 자동으로 0으로 초기화 되기 때문에 따로 굳이 초기화 하지 않아도 된다. \
또한 멤버 변수들은 클래스 내부에서 초기화하는 것은 불가능하기 때문에 아래와 같이 초기화한다.
```cpp
int Marine::total_marin_num = 0;
```

static 함수는 어떤 객체에 종속되는 것이 아니라 클래스에 종속되는 것으로, 이를 호출하는 방법도 (객체).(멤버 함수)가 아니라 아래와 같이 호출한다.
```cpp
Marine::show_total_marine();
```

## This
```cpp
Marine& Marine::be_attacked(int damage_earn) {
	hp -= damage_earn; // this->hp = damage_earn; 도 가능
	if (hp <= 0) is_dead = true; // if (this->hp <= 0) this->is_dead = true;

	return *this;
}
```
`this->hp = damage_earn;`는 이 멤버 함수를 호출하는 객체 자신을 가리키는 것\
`be_attacked()`함수는 `Marine&`을 리턴하게 되는데 위의 경우 `*this`를 리턴하게 된다. 이것은 그 객체 자신을 의미하게 된다.

만일 `be_attacked()`의 함수의 리턴 타입이 `Marine&`이 아니라 `Marine`이라면 임시 객체 `Marine`을 생성해서, `*this`의 내용으로 복사가 되고 이 임시 객체에 대한 `be_attacked()`함수가 호출된다.

# Operator Overloading
