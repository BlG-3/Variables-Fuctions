# HeadFile

## 用来存放函数声明

```c++
//Main.cpp
#include<iostream>
//将两个声明粘贴过来
#include "Log.h" 		
void Log(const* char message)
{
    std::cout<< message <<std::endl;
}
int main()
{
    InitLog();
}
```

```c++
//Log.cpp
#include "Log.h"
void initLog()
{
    Log("Hello");
}
```

```C++
//Log.h
#pragma once
void Log(const* char message);
void initLog();
```

### 解释一下头文件前的#pragma once