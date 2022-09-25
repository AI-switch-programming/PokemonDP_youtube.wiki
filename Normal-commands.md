This page explains Normal command in chat.   

## !push command
【Command Motion】  
When you input name of the button and times, this command push the button you input and the times you input.   

【How to use】  
`!push button-name times`   

【Examples】  
push A-button 3 times：`!push A 3`  
push right-cross key 3 times：`!push right 3`  

【Note】  
- You can choose button-name from `A`,`B`,`X`,`Y`,`R`,`plus`,`right`,`left`,`up`, `down`  
- Maximum is 10 times, if you input more than 10, it will be 10.  
- Minimum is 1 time, if you input less than 1 or no input, it will be 1.     

## !press command
【Motion】  
When you input name of the button and seconds, this command push and hold the button you input and the seconds you input.   

【How to use】  
`!press button-name seconds`   

【Examples】  
press A-button for 3 seconds：`!press A 3`    
push right-cross key for 3 seconds：`!press right 3`  

【Note】  
- You can choose button-name from `A`,`B`,`X`,`Y`,`R`,`plus`,`right`,`left`,`up`, `down`  
- Maximum is 10 seconds, if you input more than 10, it will be 10.  
- Minimum is 0.3 seconds, if you input less than 0.3 or no input, it will be 0.3.     

## Simplified input methods (2ways)  
### wasd-input method（for PC users）
【Explanation】  
wasd keys are widely used in PC games. In this method, wasd-keys respectively applied to up, left right and down.   
```
 w         ↑
asd  -->  ←↓→
```
【How to use】  
1. the cross keys(`up`,`left`,`down`,`right`) are written in lower-case letters of `w`,`a`,`s`,`d`.   
1. button-name of the others(`A`,`B`,`X`,`Y`,`R`,`PLUS`) are written in upper-case letters.   
1. Set number of seconds or number of times after above keys. If you add "s" after the number, the command is recognized as !press command. On the other hands, if you add no alphabets after number, the command is recognized as !push command.   

【Example】  
press A-button for 3 seconds：`A3s`  
push A button 3 times：`A3`  
press right cross key for 3 seconds：`d3s`   
push up cross key 1 time：`w1` or `w`  

【continuous input】  
You can input above commands continuously. The command and the next command splits with space. The number of maximum commands is 5.   
press right for 3 sec, push up 3 times, press right 4 sec, push A 5 times：`d3s w3 d4s A5`    

【Note】  
- You can choose button-name from `A`,`B`,`X`,`Y`,`R`,`plus`,`right`,`left`,`up`, `down`   
- Maximum is 10 times, if you input more than 10, it will be 10.  
- Minimum is 1 time, if you input less than 1 or no input, it will be 1.     
- Maximum is 10 seconds, if you input more than 10, it will be 10.  
- Minimum is 0.3 seconds, if you input less than 0.3 or no input, it will be 0.3.     
- Be careful of the difference of `a` and `A`, `a` means "left"、`A` means A-button.      

The Below English explanation is under construction.　　
### 2468入力（スマホ・タブレットの数字入力配列に最適） 
【説明】  
スマートフォンの数字入力の配列では、1から9までの数字が3×3の形で配置されている。これを十字キーに見立て（5を中心として）、2468をそれぞれ方向キーの`up`,`left`,`right`,`down`として対応づける。    
```
123       ↑
456 -->  ← →
789       ↓
```
この入力方法では方向キー(up,left,right,down)を`2`,`4`,`6`,`8`で対応させ、残りのボタンは大文字で入力する。(`A`,`B`,`X`,`Y`,`R`,`PLUS`)

【入力方法】  
1. 方向キー(`up`,`left`,`right`,`down`)は`2`,`4`,`6`,`8`の小文字1字で表し、残りのボタンは大文字で表す。(`A`,`B`,`X`,`Y`,`R`,`PLUS`)  
1. 秒数または回数は上のボタンのキーの後に、指定したい数値を続けて書く。その数字の後にsをつけると秒数として認識され、つけない場合は回数と認識される。(sは秒数をあらわすsecondsのsから。)

【入力例】  
Aボタンを3秒間押す場合：`A3s`  
Aボタンを3回押す場合：`A3`  
右方向キーを3秒間押す場合：`63s`   
上方向キーを1回押す場合：`21` または `2`  

【上級者用の連続入力例】  
入力は半角/全角の空白で区切ることで１行で連続入力が可能である。ただし５つまでで、誤った入力があった場合はその指示以降のコマンドは実行されない。  
右に3秒、上に3回、右に4秒、Aボタンを5回：`63s 23 64s A5`  

【注意】  
- 入力できるボタン名は`A`,`B`,`X`,`Y`,`R`,`PLUS`,`right`,`left`,`up`, `down`である。  
- 最大秒数は10秒数、10秒以上の場合は10秒となる。  
- 最低秒数は0.3秒, 0.3秒以下の場合や回数を指定しない場合は0.3秒となる。  
