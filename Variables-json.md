## Variables.json 

**urls**            `links for local facebook groups`
- **fb_team**

**infos**           `info for your website`
- **sitename** `Sitename late user in site clain as %s`
- **city** `City name`
- **logo_path** `you can change icon of yellow ball on you webpage`
- **Site_title** `here you can change default string > "We ❤️ <strong>Pokémon</strong> and Data"`
- **Site_claim** `here you can change default string > "Find all collected and proccessed data about PokémonGo in %s.`

homewidget
- **ulr** `default > "https://www.facebook.com/brusselopole/" you can replace it for what ever you want FB, Discord, Slack etc.`
- **image** `image path "core/img/smartphone.png" you can change it too for what do you prefer `
- **image_alt** `default > "Like us on FB", alt name to image for browsers`
- **text** `default > "<big>Like us on</big><br>Facebook!"`

i was using this home widget to use it for discord not FB

homewidget Discord example 

> 		"url"			:	"https://discord.gg/", `invitation ID link from discord`
> 		"image"			:	"core/img/smartphone.png", `i used the same image`
> 		"image_alt"		:	"Pridaj sa na Discord", `alt name to image for browsers`
> 		"text"			:	"<big>Join our</big><br>Discord" `text under image`



system

- **map_center_lat** `latitude of your city center`
- **map_center_long** `longitude of your city center`
- **zoom_level** `Zoom level of maps on you Worldopole site`
- **GMaps_Key** `Google maps API`
- **timezone** `Time zone of your city if you don't know find it here http://www.zeitverschiebung.net/en/continent/eu `
- **max_pokemon** `till now is in game 251 pokemons`
- **nest_exclude_pokemon** `pokemons numbers which will be excldue from nest page : 13 weedle 16 pigdey and etc`
- **pokeimg_suffix** ` images on your Worldopole page default > _flat.png  i'musing  _go.png` https://github.com/brusselopole/Worldopole/wiki/Change-Pokemon-Images
- **recents_show_iv** `if you are enc pokemons CP and IV used false , default > true`
- **recents_filter** `default > true` 
- **recents_filter_rating** `default > 8`
- **recents_filter_rarity** `default > 0.01`
- **only_lured_pokestops** `default > false    , i'm using true, so in pokestop page i see only lured stops`
- **captcha_support** `default > false`
- **iv_numbers** `default > false you will see under pokemon also number number of STATs ` 
- **forced_lang** `language which you want to force to user on page`
- **default_lang** `default > en`


menu

- **type** `link`
- **href** `pokemon`
- **text** `NAV_POKEDEX`
- **icon** `fa-calculator` Icons are coming from http://fontawesome.io/icons/

For editing menu more info : \
https://github.com/brusselopole/Worldopole/wiki/Editing-menu


Add Dashboard and Nests page to your site : \
https://github.com/brusselopole/Worldopole/wiki/Add-Dashboard-and-Nests-page-to-your-site

You can also add some personal page : \
https://github.com/brusselopole/Worldopole/wiki/Adding-custom-page-to-your-project