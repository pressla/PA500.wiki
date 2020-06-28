# # Welcome to the PA500 wiki!

ok here we go in the wiki pages



`void receiveEvent(int howMany) {
  //Serial.println(howMany);
  Serial.print("BUS DATA:");
  Serial.println(howMany);

  byte c[32];
  String rec;
  int chck = 0;
  int i= 0;
  while (0 < Wire.available()) { // loop through all but the last
    c[i] = Wire.read(); // receive byte as a character
    if (i!=0) rec += ",";
    rec += c[i];
    

```c++
i++;2
```

  }`

<!--eeee-->

<img src="C:\git\PA500.wiki\2020-06-27_16-10-23.png" alt="LPF board" style="zoom:50%;" />



<!--we comment-->

```c++
cvoid receiveEvent(int howMany) {
  //Serial.println(howMany);
  Serial.print("BUS DATA:");
  Serial.println(howMany);

  byte c[32];
  String rec;
  int chck = 0;
  int i= 0;
  while (0 < Wire.available()) { // loop through all but the last
    c[i] = Wire.read(); // receive byte as a character
    if (i!=0) rec += ",";
    rec += c[i];
      
```

