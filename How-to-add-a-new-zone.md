_Word of advice, I probably won't be very good at documenting this however this should be a basic guide to get you there. If you need further support please open up a issue or ideally, join the project's Slack workspace. [Click me to join!](https://join.slack.com/t/pld-samp/shared_invite/enQtNTU2NzIxNDk2MTgxLTU3NWM1ZDgxZjFmOGU2M2M1MjljMjVhMzgxMzVmYTcyMTNiYzRlOWE1MGJkZDdiNzMxMGRlNzU3OWJmNWIzNGY)_
### Utilities required
* Some sort of gangzone creation tool, I would recommend [this](https://dev.prineside.com/en/gtasa_gangzone_editor/).
* Zones.pwn already opened up.

***

### Instructions
* Open up your gangzone creation tool, I'm going to use dev.prinesides' one for this tutorial.
* Press the + located on the left sidebar of the page.
* Name the zone whatever you want, ideally the streetname or general area. You can find this out using some sort of map mod, [here is mine](https://www.upload.ee/files/9598548/map.rar.html).
* Resize it to whatever you want.
  * You can continue creating as many gangzones as you want. For now, we're going to be content with just one.
* Click the diskette button, at the top of the sidebar on the left. Hovering over it should give you some text saying 'export'.
  * Leave the template alone. PLD was built with a similar template in mind.
* Copy the exported line over into the zones.pwn.
* Add a comma after the last streetname (the whole entire line! not just the name. right after the curly bracket, it looks like this } ). This will most likely be Dona Avenue if this is a fresh copy of PLD.
  * It will look like this ```{ "Dona_Avenue", "Idlewood,_Los_Santos_County", 1967.0, -1819.0, 2074.0, -1803.0, 0xFF0000FF }```
  * You want to change it to look like this ```{ "Dona_Avenue", "Idlewood,_Los_Santos_County", 1967.0, -1819.0, 2074.0, -1803.0, 0xFF0000FF },```
* Paste that exported line in.
  * It should currently look similar to this ```{ "Zone 1", -279, -151, 98, 187, 0xFF0000FF },```
  * Get rid of the comma on the end. It should now look like this ```{ "Zone_1", -279, -151, 98, 187, 0xFF0000FF }```
  * **_NOTE! All spaces should be signified using a underscore, `_`. Textdraws do not count spaces._**
* Add in the city/town and county of the zone. It should be a string after `"general area"`, or in my case, `"Zone 1"`.
  * It should now look like this ```{ "Zone_1", "City/Town,County", _-279, -151, 98, 187, 0xFF0000FF }```
* Save the zones.pwn and compile the script from main.pwn! That's it!
  * If you would like to check if the zone works, uncomment ```#SHOW_GANGZONES``` from main.pwn.