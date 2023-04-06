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