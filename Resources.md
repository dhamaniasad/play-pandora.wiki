## Accessing Play Music
[playmusic node package](https://github.com/jamon/playmusic) - Allows Playlist and Playlist entry access. Caveat is that is requires the less secure access setting, the username/password, and that a device must be registered with Google Play which the library will masquerade as. 
This seems to be our best bet though. We can store the credentials temporarily on the browser side, and discard ASAP. 

## Accessing Pandora
Because [pianobar](https://github.com/PromyLOPh/pianobar) exists, we know that it is _technically_ possible to access Pandora programmatically. Their developer center seems to have some restrictions. The help center makes no mention of an API. There seems to be an unofficial API, and there's [a wrapper](https://github.com/dlom/anesidora) for it. It also requires username and password to be transmitted. We def do not want to store credentials. So throw them away ASAP.