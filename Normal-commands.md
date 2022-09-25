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

### 2468-input method（for smart-phone users） 
【説明】  
The array of smart-phones's input-number mode shows as below.
The number of 2468 applied as `up`,`left`,`right`,`down`. Almost same as wasd-input mode. wasd-keys changed to 2486-keys respectively.   
```
123       ↑
456 -->  ← →
789       ↓
```