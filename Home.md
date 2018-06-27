Welcome to the KC wiki!

https://stackedit.io/editor

> 위키 작성법은 상기의 web page를 활용하세요.


Markdown 이란?
Markdown은 마크업 언어이며, 특수기호와 문자를 이용한 간단한 구조의 문법을 사용하여 컨텐츠를 작성할 수 있
습니다. Markdown을 사용하면 글자를 굵게 또는 기울임꼴로 서식을 지정할 수 있고, 이미지를 추가, 목록을 만드
는 것 등을 할 수 있으며, 별도의 도구없이 작성이 가능하고 다양한 형태로 변환이 가능합니다.
Markdown 사용법(문법)
1. text 강조
글자체를 굵게 표현 : bold 기울임꼴 표현 : italic 취소선 표현 : text
2. 목록
순서가 있는 목록은 숫자와 점을 사용하여 나열할 수 있습니다.
1. 첫 번째
2. 두 번째
3. 세 번째
순서가 없는 목록은 * , -, + 를 사용하여 나열할 수 있습니다.
첫 번째
두 번째
세 번째
네 번째
다섯번째
글자체를 굵게 표현 : **bold**
기울임꼴 표현 : *italic*
취소선 표현 : ~~text~~
1. 첫 번째
2. 두 번째
3. 세 번째
* 첫 번째
* 두 번째
‐ 세 번째
‐ 네 번째
+ 다섯번째
3. 이미지 삽입
문서 작성 중 이미지 삽입을 할 경우
4. 헤더
문장을 작성할 때 앞에 '#'을 붙여 Header를 작성할 수 있습니다. '#'의 개수에 따라 header 사이즈를 조정할 수 있
습니다.
![image제목](이미지경로)
(ex) ![Image of Yaktocat](https://octodex.github.com/images/yaktocat.png)
![](github.png)
This is a H1
This is a H2
This is a H3
This is a H4
This is a H5
This is a H6
5. 인용구
문장을 작성할 때 앞에 '>' 기호를 붙여 인용문를 작성할 수 있습니다. 인용문안에 인용문을 넣으려면 >를 더 추가하
면 됩니다.
As Kanye West said:
We're living the future so the present is our past.
6. 링크
1) 인라인링크 GitHub
2) URL 자동 링크 http://github.com
7. 코드
# This is a H1
## This is a H2
### This is a H3
#### This is a H4
##### This is a H5
###### This is a H6
As Kanye West said:
> We're living the future so
> the present is our past.
1) 인라인링크 : [텍스트](링크주소)
[GitHub](https://github.com)
2) URL 자동 링크 : 모든 URL은 자동으로 클릭 가능한 링크로 변환됩니다.
http://github.com
문장에 코드나 커맨드를 추가할 경우 ( `` )를 추가하여 문장을 작성할 수 있습니다.
Use git status to list all new or modified files that haven't yet been committed.
8. 코드 블럭
블럭 코드 첫 줄과 마지막 줄에 Back quote(`) 또는 물결 (~) 3개를 삽입하여 코드 블럭을 작성할 수 있습니다. 또는
코드 제일 앞에 공백을 4개 추가합니다.
9. 문법강조
코드 첫 줄에 Back quote(`) 또는 물결 (~) 3개를 삽입하고 해당 문법명을 작성합니다.
10. 줄넘기기(개행)
각 문장 라인 끝에 2개 이상의 공백을 넣으면 줄넘기기(개행)가 됩니다.
Use `git status` to list all new or modified files that haven't yet been committed.
```
function fancyAlert(arg) {
if(arg) {
$.facebox({div:'#foo'})
}
}
```
function fancyAlert(arg) {
if(arg) {
$.facebox({div:'#foo'})
}
}
```javascript
다음줄부터 코드 작성 후, 마지막 줄
```
function fancyAlert(arg) {
if(arg) {
$.facebox({div:'#foo'})
}
}
First Header Second Header
Content from cell 1 Content from cell 2
Content in the first column Content in the second column
11. 수평선
수평선을 그리고 싶은 경우 -, *, _ 를 3개 이상 나열하면 됩니다.
12. 표만들기
표의 첫 번째 행의 경우 (-)으로 행을 나누고 각 열을 (|)로 분리하여 테이블을 만들 수 있습니다.
13. 체크박스
작업목록을 만들 때에는 [ ]로 목록 리스트를 작성하고 완료된 작업은 [x]로 표시합니다. 작업목록 리스트 항목이 ( )
로 시작할 경우, 앞에 \ 를 추가하여 처리합니다.
Finish my changes
Push my commits to GitHub
Open a pull request
(Optional) Open a followup issue