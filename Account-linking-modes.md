
# Velcord Linking Modes

**Velcord has three types of handling linking requests**  
**all url or codes are being obtained on minecraft server.  
command /[dc, discord] <link> or <unlink>**   
**It's possible to change name of the values that are shown in <> in config**


* **Local code**  
*Player needs to write directlty to discord application. This implies that player must be first on your discord server to use this command.*
  #### Set values in config to 

  * DiscordOAuth2 to false 
  * RedirectExternally to false

* **OAuth2(Internal)**  
*Velcord uses existing OAuth2 flow that can instantly invite player to the server grant them specified roles and change nicknames*
  #### Set values in config to 

  * DiscordOAuth2 to true 
  * RedirectExternally to false

* **OAuth2(External)**  
*Velcord only provides url to the player and stores player codes in database which you have to handle yourself! Like inviting, giving role and chaning nickname. You only have to do it once after that velcord will manage player*
  #### Set values in config to  
  * DiscordOAuth2 to true
  * RedirectExternally to true