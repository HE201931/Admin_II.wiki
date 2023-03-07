## 1. Demande du client

Le client a besoin de 3 serveurs webs différents : 

* Le premier utilisé pour revendre les produits en B2B (www.woodytoys.be)
* Le second réservés aux revendeurs uniquement (b2b.woodytoys.be)
* Le troisième servant à la gestion interne de l'entreprise (ERP)

## 2. Besoins techniques

* Les sites webs de l'intranet de l'entreprise et réservés aux revendeurs doivent être réalisés de manière dynamique avec du PHP et une base de données MySQL (base de données commune aux deux sites).
* Le site vitrine des revendeurs doit être réalisé de manière statique avec une page html (et css).

## 3. Choix architecturaux

* Les sites liés aux revendeurs (statique et dynamique) doivent être accessibles depuis l'extérieur de l'entreprise (DMZ 1 : voir schéma. Cette DMZ est accessible depuis l'extérieur de l'entreprise)
* Le site de l'intranet de l'entreprise ne peut être accessible depuis l'extérieur (Trusted Zone : tous les services mis en trusted zone ne sont pas accessibles depuis l'extérieur).
* La base de données doit pouvoir être contactée depuis l'ERP interne et le b2b des revendeurs. Elle sera donc mise dans une seconde DMZ (DMZ 2 : voir schéma). Les IPs internes des machines sont utilisées pour l'envoi de requêtes. Pour blocker les requêtes d'autres machines, un fichier .htaccess est configuré et des commandes telles que
```
CREATE USER 'username'@'192.168.0.100' IDENTIFIED BY 'userpassword';
```
sont appliquées.
 
## 4. Solutions logicielles

| Solution | OS | Inclus PHP | Inclus MySQL | Open-Source |
| --- | --- | --- | --- | --- |
| IIS | Windows | ❌ | ❌| ❌|
| Xampp | Cross-plateforme | ✔️ | ✔️| ✔️|
| NGINX| Cross-plateforme | ❌ (peut être configuré par la suite) | ❌| ✔️|
| Wamp | Windows | ✔️ | ✔️| ❌|
| EASYPHP | Windows |✔️ | ✔️|❌|
| Apache HTTP Server | Cross-plateforme | ✔️ | ❌| ✔️|

Sur base de ce tableau, toutes les solutions fonctionnant sur Windows peuvent être éliminées. Le client ne vise pas la performance mais cherche quelque chose de facile et simple à utiliser et à maintenir. Nous nous tournons de ce fait vers XAMPP (qui fournit le web serveur (avec Apache) et le serveur de base de données (avec MySQL)).

## 5. Sources

* [slant.co](https://www.slant.co/versus/11127/21759/~xampp_vs_easyphp-devserver) : Consulté le 07/03/2023
* [javatpoint.com](https://www.javatpoint.com/xampp-alternatives) : Consulté le 07/03/2023
* [g2.com](https://www.g2.com/products/apache-server/competitors/alternatives) : Consulté le 07/03/2023
* [quora.com](https://www.quora.com/What-is-the-difference-between-an-XAMPP-server-and-an-Apache-server) : Consulté le 07/03/2023
* [similartech.com](https://www.similartech.com/compare/apache-vs-iis) : Consulté le 07/03/2023

## 6. Schéma global de l'architecture 

![x drawio](https://user-images.githubusercontent.com/71380301/222974878-d905e539-bfd3-4355-944a-8fe15b56165c.png)