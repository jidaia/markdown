# markdown的使用说明

## 一  标题

语法: 用#加空格 一共有六级标题

快捷键：

* Ctrl+数字1到6 可以变成1到6级标题
* Ctrl+0可以把文本变成普通文本
* Ctrl+加减来控制标题的集数

## 二 段落

### 1 换行

* 直接换行enter相当于两次换行
* shift加enter相当与一次换行

这是文本一

这是文本二
这是文本三

### 2 分割线

* 用--- or *** 

---

## 三 文字显示

### 1 字体

语法

* 粗体: 用一对**包围字体
* 删除线: 用一对~~包围字体
* 下滑线: 用html 双标签u来包围
*   斜体: 用一对*包围
* 高亮: 用一对==包围

**加粗**

~~删除线~~

<u> 下划线</u>

*斜体*

1*2\*3\*4  连乘需要 \ * 来转义不需要空格

### 2 上下标

x^2^

H~2~o

## 四 列表

### 1 无序列表

我一般用*

* 破面
* 小孩
* 虎皮
  * mk
    * 按tab就行

### 2  有序列表

数字加.加空格

1. pomian
2. jidai
3. hupi
4. shiwei

### 3 任务列表

用* [ ] 生成

* [ ] 

## 五 区块显示

用>加enter

>uvhnqiuowv
>
>>evrenb
>>
>>>
>>>
>>>>

## 六 代码显示

### 1 行内代码

用``包围代码

`int a = 3`

`       流弊                                                                `

### 2 代码块

用```   两次包围

```text




```

```java
import java.util.*;
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        PrintWriter pw = new PrintWriter(System.out);
        StreamTokenizer st = new StreamTokenizer(br);
        int cnt = 0;
        String s;
        while((s=br.readLine() )!= null){
            int a = 0,j=0,b=0,c=0;
            for(int i = 0; i<s.length(); i++){
                if(s.charAt(i)>='0' && s.charAt(i)<='9'){
                    a = a*10+s.charAt(i)-'0';
                }
                else {
                    j=i;
                    break;
                }
            }
            char ch1 = s.charAt(j);
            for(int i = j+1; i<s.length(); i++){
                if(s.charAt(i)>='0' && s.charAt(i)<='9'){
                    b = b*10+s.charAt(i)-'0';
                }
                else  {
                    j=i;
                    break;
                }
            }
            if(s.charAt(j+1)=='?'){
                continue;
            }
            else{
                for(int i = j+1; i<s.length(); i++){
                    c = c*10+s.charAt(i)-'0';
                }
            }
            if(ch1=='+'){
                if((a+b)==c){
                    cnt++;
                }
            }
            else if(ch1=='-'){
                if((a-b)==c){
                    cnt++;
                }
            }
        }
        pw.println(cnt);
        pw.flush();
        pw.close();
        br.close();
    }
}

```

## 七 链接

用[] 加() 前面是文字 后面是地址

[b站](https://www.bilibili.com/)

点击用ctrl加左键

## 八 图片插入

用！[](地址 "图片说明")

![1](D:/trae_projects/projects/img/14-真实之泪.png "真实之泪")



## 九 表格

用| 分格  ctrl 加 enter 向下加一行

| 罗   | 柴   | 孟   | 夏   |
| :--- | :--- | :--- | ---- |
| 25   | 18   | 18   | 18   |
| 1    | 2    | 3    | 4    |
| 5    | 6    | 7    | 8    |
|      |      |      |      |























​	