# Background
![Ice Bear GIF](https://i.kym-cdn.com/photos/images/original/001/001/592/fb8.gif)
# Setup
1. Download newest MiHome app.
2. Setup device in app. I used US servers without issue.
3. Install [MiHome 5.4.49](https://www.apkmirror.com/apk/xiaomi-inc/mihome/mihome-5-4-49-release/)
4. Login using existing MiHome creds.
5. Head over to file editor and locate `Smarthome/logs`.
6. `CMD`+`F` the word `token`.
7. Copy pasta the 31 character token. 
8. Uninstall app
9. Resume use of the current MiHome app if desired.
10. Snippet added to `configuration.yaml
### Resources
- [HA Xiaomi Miio](https://www.home-assistant.io/integrations/xiaomi_miio/)
- [Integrating the Roborock S4 in Home Assistant ](https://aarongodfrey.dev/home%20automation/integrating_the_roborock_s4_in_home_assistant/)
- [Home Assistant Roborock in detail step by step](https://home-automations.net/home-assistant-roborock-in-detail-step-by-step/)
# Lovelace Dashboard
## Vacuum Card
Vacuum cleaner card for Home Assistant Lovelace UI  care of [denysdovhan](https://github.com/denysdovhan/vacuum-card).
![](https://user-images.githubusercontent.com/3459374/83282788-c9e30280-a1e2-11ea-8e13-6208169ddc0a.png)
1. Download [HACS](https://hacs.xyz/).
2. Navigate to `HACS` > `Frontend` and search for `Vacuum Card`. 
3. Head to Lovelace and you should see a new UI element called `Vacuum Card`.
# End Result
![Icy Nights](https://64.media.tumblr.com/633537d711cb58cd752b7001d6fc7741/tumblr_ojkvys9yPi1vnqmpbo1_500.gifv)
### Resources
[Vacuum Card](https://github.com/denysdovhan/vacuum-card)
