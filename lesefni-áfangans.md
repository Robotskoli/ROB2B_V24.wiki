## Uppsetning á hugbúnaði
Farið á þessa síðu lesið og setjið uppV5 pro [V5 pro](https://www.vexrobotics.com/vexcode/pro-v5)

## Uppsetning á vélbúnaði
Hér eru leiðbeiningar á uppsetningu mismunandi vélmenna sem hver fyrir sig hentar við ákveðin verkefni, það er ykkar að velja hverju sinni.
Skoðið þessar leiðbeinigar hér er [slóð](https://www.vexrobotics.com/v5/downloads/build-instructions). Þið þurfið ekki að byggja vélmenni sem ég legg til þið megið hanna ykkar eigið og þá er gott að hafa skoðað leiðbeiningarnar hér fyrir ofan.  Munið bara að skoða vel hvernig vélmennin eru sett saman þ.e hvaða hlutir og í hvað röð, vélmennið ykkar verður betra því betur sem það er sett saman :-). Góður frágangur á efni og verkfærum eftir hvern tíma er forsenda þess að allt virki vel og klárist tímanlega. 

## Útvarpsbylgjur -WiFi
Hér lesefni um WiFi á [VEX V5](https://kb.vex.com/hc/en-us/articles/360061110671-Understanding-the-V5-Robot-Radio) 

## Tölvan (controler/CPU)
Hér er lesefni um [V5 tölvuna](https://kb.vex.com/hc/en-us/articles/360060662352-Understanding-the-V5-Robot-Brain)

## Rafhlaðan
[Rafhlaðan](https://kb.vex.com/hc/en-us/articles/360060529912-Understanding-the-V5-Robot-Battery)

## Fjarstýring
[Fjarstýring](https://kb.vex.com/hc/en-us/articles/360060527672-Understanding-the-V5-Controller)

## Mótorar
[SmartMotor](https://kb.vex.com/hc/en-us/articles/360060929971-Understanding-V5-Smart-Motors)

## Forritun í V5 pro
[Forritun][(https://kb.vex.com/hc/en-us/categories/360002333191-V5?sc=vexcode-v5)](https://kb.vex.com/hc/en-us/categories/360002333191-V5?sc=vexcode-v5#section-19498638342548)

## V5 Klasar
Skoðið vel þetta efni hér um Vex klasasafnið: [Vex Klasasafn](https://api.vexcode.cloud/v5/)

## Vélbúnaður, rafbúnaður tækniupplýsingar
[Tækniupplýsingar](https://kb.vex.com/hc/en-us/categories/360002333191-V5?sc=get-started)

## Elta lit
``` C++
  const int CENTER_FOV =158;
  const int OFFSET_X = 15;
int main() {
  // Initializing Robot Configuration. DO NOT REMOVE!
  vexcodeInit();



  vexcodeInit();
  
  while(true){
    Brain.Screen.clearLine();
    Vision1.takeSnapshot(BLUE_2);
    if(Vision1.largestObject.exists){
      Brain.Screen.print(Vision1.largestObject.width);
      if(Vision1.largestObject.width < 50){
        RightMotor.spin(reverse);
        LeftMotor.spin(reverse);
      }
      else if(Vision1.largestObject.centerX > CENTER_FOV + OFFSET_X){
        RightMotor.spin(reverse);
        LeftMotor.spin(forward);
      }
      else if (Vision1.largestObject.centerX < CENTER_FOV - OFFSET_X) {
        RightMotor.spin(forward);
        LeftMotor.spin(reverse);
      }
      else{
        RightMotor.stop(brakeType::brake);
        LeftMotor.stop(brakeType::brake);
      }
  }
  
  }
}
```