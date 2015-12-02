# autocofig de thunderburd...
- https://forum.yunohost.org/t/autoconfig-thunderbird-et-ssowat/699/4
- https://github.com/tuxmouraille/well-known_ynh/tree/master/scripts
- voir [automx](https://automx.org/en/)

# ajouter la possibiliter d'utiliser: https://domain.std/app/?sso
utiliser dans: 
- https://github.com/Kloadut/SSOwat/blob/unstable/helpers.lua#L490-L498
- https://github.com/Kloadut/SSOwat/blob/unstable/helpers.lua#L211-L220
- https://github.com/courgette/yunohost-ssowat-design/blob/master/assets/js/ynhpanel.js#L180

il faudrait avoir dans /etc/ssowat/conf.json dans le tableau "users" 3 champs:
 "access_uri" : "name" : "redirect_uri" ;

modifier leur usage...: => iterateur lua
 function has_access (user, url)  => use access_uri
 function get_data_for(view)     => use redirect_uri if exist (access_uri if not?)

- "sudo yunohost app setting $app redirect_uri -v [...] "  ???
pour yunohost je dirais que ca se passe par ici... en python...
https://github.com/YunoHost/yunohost/blob/unstable/src/yunohost/app.py#L240

les config des appli sont dans: /etc/yunohost/apps/zzzzz/settings.yml

qq'un a deja ouvert une demande dans ssowat qui presente le meme genre de probleme (meme si different...)
https://github.com/Kloadut/SSOwat/issues/47
