스터디 진행 -정성학  
# [progress]  

# [앱의 구조가 보여서 개발 방향이 보이는 정도의 공부가 목표.]  
[xml]  
1. linear layout  
2. relative layout  
3. grid layout  
4. table layout(지금은 쓰이지 않는다.)  
5. list layout  
6. button  
7. spinner  
8. drawer layout, drawer  

tool bar(최신) = action bar  

[java]  
1. activity  
button click listen  
2. list view(어렵), grid view 자바와 함께, 다른 layout을 함께 공부.  
3. life-cycle(생명주기)  
4. fragment  
  
마무리. 개발스타일 or React공부  
  
  
  
## [09/04]  
### linear layout공부
[orientation]  
![](https://github.com/jshagold/Android-2017summer-/blob/feature/hak/image_hak/linearlayout%20vertical.PNG?raw=true)  
linear layout을 가로(horizontal)로 표현할지 세로(vertical)로 표현할지 선택해준다.(default값은 horizontal이다)  
ex) android:orientation="vertical"
  
[wrap_content]  
자신의 내용물 만큼만 표시해준다.  
ex) android:layout_width="wrap_content"    
  
[match_parent]
layout 또는 view위젯을 상위 layout이 허용하는 최대 크기에 맞게 늘릴때 사용되는 값이다.
ex) android:layout_width="match_parent" 
![](https://github.com/jshagold/Android-2017summer-/blob/feature/hak/image_hak/layout%EA%B3%B5%ED%86%B5.PNG?raw=true)  
  
[padding, margin]  
padding은 view와 내용사이의 공간이고 margin은 layout과 view사이의 공간이다.(default값은 둘다 0이다)  
![](https://github.com/jshagold/Android-2017summer-/blob/feature/hak/image_hak/padding,%20margin.PNG?raw=true)  
ex) android:padding="30dp"   android:layout_margin="30dp"  
  
[layout_weight]  
weight는 가중치이다. weight는 화면에서 얼마나 많은 공간을 차지해야 하는지에 대한 값을 할당한다.(default는 0이다)    
하나의 가중치가 1이고 나머지가 0이면 가중치가 1인것이 화면을 전부 차지한다.  
> 소수점 단위 사용 가능. (예. 1.2)   
> 특정 단위가 아닌 전체에 대한 비율의 개념으로 사용.   
> 지정하지 않았을 때의 기본 값은 0. (내용만큼의 크기 차지.)   
> 가중치가 적용되는 방향(width 또는 height)의 값이 "0dp"이어야 함.  
layout_weight 속성을 사용할 때 주의할 점은 orientation 속성에 의해 결정된 방향에 따라, layout_width 또는 layout_height 속성 값이 "0dp"로 설정되어야 정확히 의도하는 결과가 표시된다는 것입니다.  
ex) android:layout_weight="1.0"  
![](https://github.com/jshagold/Android-2017summer-/blob/feature/hak/image_hak/weightSum.PNG?raw=true)  
레이아웃 전체의 weight합을 정함으로써 할당되지 않은 만큼 공백이 만들어진다.  
  
  
출처: http://recipes4dev.tistory.com/89, https://developer.android.com