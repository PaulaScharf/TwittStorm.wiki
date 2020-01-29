# Testing with Jmeter
## Device Specification
* screen resolution: 1920x1080
* Download speed: 95'000 kbit/s
* PC similar to: https://de.pcpartpicker.com/guide/G4V323/modest-amd-gaming-build

### API
  
Date of test run: 29.01.2020  

| label | Anzahl der Proben | Durchschnitt (ms) | Min (ms) | Max (ms) | Std. Dev. (ms) | % Fehler | Durchsatz | Kb/s | sent Kb/s | Durchschnittliche Bytes | 
| ------------- | ------------- | ----- | -----| --- | -- | -- | -- | -- | -- | -- |
GET severe weather warnings (demo data) |	5 |	20	| 7	| 60	| 20.093780132170252	| 0.0	|2.077274615704196	| 20.028254180515162	|0.37528887100124636	|9873.0|
GET severe weather warnings	|5	|837	|605	|1378	|279.2399684858884	|0.0	|1.6931933626820184	|604.0586374026415	|0.3058991915001693	|365319.2|
POST to get tweets	|5	|375	|3	|720	|316.8574442868591	|0.0	|3.1645569620253164	|1.4005636867088607	|1.9963904272151898	|453.2|
Gesamt	|15	|410	|3	|1378	|414.091691402869	|0.0	|4.144791378833932	|506.82676283158327	|1.3708033987289305	|125215.13333333333


### Client
  
Date of test run: 29.01.2020  
  
| label | Anzahl der Proben | Durchschnitt (ms) | Min (ms) | Max (ms) | Std. Dev. (ms) | % Fehler | Durchsatz | Kb/s | sent Kb/s | Durchschnittliche Bytes | 
| ------------- | ------------- | ----- | -----| --- | -- | -- | -- | -- | -- | -- |
load main page and draw aoi	|5	|5309	|4337	|6292	|620.9281439909144	|0.0	|0.10772611711983453	|1.5733904371525833	|0.0	|14956.0|
test responsiveness of the layermenu	|5	|724	|580	|1026	|156.48974407289455	|0.0	|0.12254601602901889	|1.6278036230729638	|0.0	|13602.0|
test responsiveness of page navigation	|5	|554	|496	|605	|41.31343607108937	|0.0	|0.12420200213627444	|0.4936544420846064	|0.0	|4070.0|
load main page and draw aoi (demo)	|5	|3562	|3474	|3639	|68.90979611055789	|0.0	|0.11562565039428346	|1.6414777391716577	|0.0	|14537.2|
Gesamt	|20	|2537	|496	|6292	|2023.095459932625	|0.0	|0.39035815360593346	|4.494951266224261	|0.0	|11791.3|
