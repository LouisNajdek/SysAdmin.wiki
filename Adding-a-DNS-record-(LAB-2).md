Adding a DNS record

Right now the firewall can only be accessed by IP and not name, so were going to make a DNS record on the server so it can be accessed. The following images detail the important steps.
 
![](https://lh6.googleusercontent.com/JZHLrBau-H5SiaRj4t-CGhdL0gJ3LzOry_ErLRIPU3MXCZu22lmf5Q2TA_8sI-JphrVYQ9ztPZR903S2DCdBllSHXcFFFRaIUiJd-GHsSFy_564o6Y9-6ZtoH1NAX7WJhrK1copj)

![](https://lh6.googleusercontent.com/JZHLrBau-H5SiaRj4t-CGhdL0gJ3LzOry_ErLRIPU3MXCZu22lmf5Q2TA_8sI-JphrVYQ9ztPZR903S2DCdBllSHXcFFFRaIUiJd-GHsSFy_564o6Y9-6ZtoH1NAX7WJhrK1copj)

![](https://lh3.googleusercontent.com/yWItre4Xy8JRatQk54cFhppZ2hTdHJMAobRsEA6V9ZkBceGY-o8FPD_WpYi-VvkJ5oOWUKUE0hQ1MrcwNluwARbeEdTgPD5hGUHRqtQgmX74o04pIqW9dv2-6OkbgSkGTNR_sdXv)

Reverse DNS
In the DNS manager right click reverse lookup zones and make a new zone. Follow the wizard defaults until this. Put 10.0.5 in.

![](https://lh6.googleusercontent.com/DNkSM1xOW12cSwQlBI8PQ4hkS-Hmg5eYklojceK4884PssJMc8MidEPNxRn9tgGaqA86VjJ5s_4kzmVMTuMDBnmVR4EdQGjIpU_49dJ2HgyxgUKBtB0ihAsZZXD2aeP57tqJ-IW9)

Go back into fw01 properties and enable PTR record checking. May need to check and re-check. Same for ad

https://lh4.googleusercontent.com/cKnTskm0qtLijhfYgfwCfbnDhbTuC5ITPHerch2f-P1wRi9UMNtbwVmwCYNiLbAo4YhlUY4Yws7FFkRCCQ5g5fj2w40WVRW_8kfxw026qxgjd1pxHwWVRlGAEKqCURLPpYBkVo2h

Create named domain users on ad01
Creating a named domain administrator account and a named non-privileged user account.

![](https://lh5.googleusercontent.com/hgblCSyMQMsh5G2-OxD4ZnlxLoCMy6GHsXLSk9NjKzsUQJYu0a_U0ebRLOtN3_vp67AR-YErdGtqvovb0uS2gF1USx4BfJ2rUB9QgpL2uiBoyVU2sBs9ZXvX2DkSR7LDyxlCPFBx)

In the louis.local domain user folder, right click and add a new user.

![](https://lh4.googleusercontent.com/AtpMgKSJKnTGPLt4QH22Jdgo5AWJ4f4LbAvRCwinS81EvUKjC8XFOxt-vZBN7S5HnGuSgqesIoMLZ4zhZk6ZHXV-fduzUU2AUh1tsrxI)

^ Admin user
Password: C00lP-word

Nonadmin- louis.najdek
Password: L4meP-word
Right click user and add to domain admins.

Preping Wks01f to join louisnajdek.local

Change preferred DNS server 

![](https://lh4.googleusercontent.com/b18wcYVFxfIN2x-FpQNuBqqeaWFQuu2gv37r5lZ0u7OF0iav4NgdAixw-6iq85nNzFYo6ToeUBBZznHRy4RNO3NTYXfU13g6DKHfAutlmVvuGixNOvEfq4LbZTcDHbA9wYTYyT5B)

![](https://lh3.googleusercontent.com/gOy304Q4IoGyAjW4dFk0NQnKErlbJAh_fc-Mg4GpAy50shFc7uHZmXkWl6UMEDUtO8dIl-tKDGIWAK5c3o3-lRtwfU0YkpklHNTlE8dEexcCBZS0Ckh5k2P8slxLOJKSWaaBW4h9)
Use the admin account credentials

![](https://lh4.googleusercontent.com/fybY3g6g5cdYf-QlTaUDSx2M_NU14BOWzFCSgjYk8YLE2ifye7ECabjckJaVy3w4QaQW2WY7xEZxXRxuGT1Z8sB5eflBEfpqixRpDpiXJB3virO6M74iFIjvhwlYEhUjdIerlnAk)
You’re in the domain. To congratulate you, the workstation will restart.

![](https://lh4.googleusercontent.com/PTMDnQHm5yVW754GsOosVlblAX6cfocwTzeyten7NVT7oK25dfAxi8R632RQauhQQBmxKVA4XtQFXqcCfeWvpzdBRyPiOHgP-YO-rE1cif-OLZ6S2JhjUv04PAp09Bwwx3_Cd4Wp)

