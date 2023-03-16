## 1. Besoins fonctionnels du client

* Le client doit pouvoir héberger trois sites web simultanément.

## 2. Besoins techniques du client

Trois sites distincts doivent être fonctionnels :
* Un premier utilisé pour revendre les produits en B2B (www.woodytoys.be).
* Un second réservés aux revendeurs uniquement (b2b.woodytoys.be).
* Un troisième servant à la gestion interne de l'entreprise (ERP).
* Les sites webs de l'intranet de l'entreprise et réservés aux revendeurs doivent être réalisés de manière dynamique avec du PHP et une base de données MySQL (base de données commune aux deux sites).
* Le site vitrine des revendeurs doit être réalisé de manière statique avec une page html (et css).

## 3. Choix architecturaux

* Les sites liés aux revendeurs, dont un statique et l'autre dynamique, doivent être accessibles depuis l'extérieur de l'entreprise. Ils sont mis dans une première DMZ accessible depuis l'extérieur.
* Le site de l'intranet de l'entreprise ne peut être accessible depuis l'extérieur. Il est donc mis en Trusted Zone qui ne sera accessible qu'en interne dans l'entreprise.
* La base de données doit pouvoir être contactée depuis l'ERP interne et le b2b des revendeurs. Elle sera donc mise dans une seconde DMZ sur laquelle les IPs seront filtrées par un parefeu pour être accessible uniquement par les serveurs Web. Les IPs internes des machines sont utilisées pour l'envoi de requêtes. Pour blocker les requêtes d'autres machines, un fichier .htaccess est configuré et des commandes telles que
```
CREATE USER 'username'@'192.168.0.100' IDENTIFIED BY 'userpassword';
```
sont appliquées.
 
## 4. Solutions logicielles

| Solution | OS | accepte PHP | Documentation | Open-Source | Prix | Sécurité |
| --- | --- | --- | --- | --- | --- | --- |
| IIS | Windows | ❌ | Complète| ❌| Gratuit (dépend de l'utilisation) | Moyenne : beaucoup d'options complexes sont à configurer. De plus; il existe une dépendance vis-à-vis des mises à jour dotnet (code) |
| NGINX| Cross-plateforme | ❌ (peut être configuré par la suite) | Complète | ✔️| Gratuit | Elevée : beaucoup d'options de base offrent une bonne sécurité |
| Apache HTTP Server | Cross-plateforme | ✔️ | Complète| ✔️| Gratuit | Elevée : beaucoup d'options de base offrent une bonne sécurité |
| Lighttpd | Cross-plateforme | ✔️ | Moyenne | ✔️| Gratuit |Moyenne : beaucoup d'options complexes sont à configurer [2] |

Sur base de ce tableau, toutes les solutions fonctionnant sur Windows peuvent être éliminées. Le client ne vise pas la performance mais cherche quelque chose de facile et simple à installer, utiliser et maintenir avec une documentation claire. Nous nous décidons de nous tourner vers apache, étant donné qu'il contient nativement les modules nécessaires (contrairement à NGINX [4]) à l'hébergement de code PHP et que la sécurité qu'il propose (pas de .htaccess avec NGINX [3]) est très bonne et bien documentée.

## 5. Sources

* [1][similartech.com](https://www.similartech.com/compare/apache-vs-iis) : Consulté le 07/03/2023
* [2][wiki.alpinelinux.org](https://wiki.alpinelinux.org/wiki/Lighttpd_Advanced_security)  : Consulté le 16/03/2023
* [3][hostinger.com](https://www.hostinger.com/tutorials/nginx-vs-apache-what-to-use/) : Consulté le 16/03/2023
* [4][theserverside.com](https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/Nginx-PHP-FPM-config-example) : Consulté le 16/03/2023

## 6. Schéma global de l'architecture 

![x drawio](https://user-images.githubusercontent.com/71380301/225567708-1f7a69ef-e71d-49bb-9209-81a2bae1f3a4.png)
