**Alla buggar har med den automatiska öppningen av dagens lucka att göra.**

Vi använder oss av minute() (som utgår ifrån systemtiden) och modulo för att räkna ut när 10 minuter har gått och det är dags att öppna dagens lucka, detta skapar en rad buggar som vi är osäkra på hur man kan lösa.

* Om man försöker starta sketchen när luckan är öppen (pga systemtiden) kommer den att krascha och man måste vänta en minut tills den stängs igen för att kunna starta sketchen.

* När dagens lucka öppnas automatiskt börjar inte nedräkningen för svaret men en gång utan man måste vänta en minut innan den nedräkningen börjar.

* Om dagens fråga öppnas samtidigt som man har en annan fråga öppen kommer den frågan man kollar på att bytas ut mot dagens.