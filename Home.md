Welcome to the Admin_II wiki!


![x drawio](https://github.com/HE201931/Admin_II/assets/71380301/b6f66ed3-f599-45eb-b297-d5c6feebfcdf)

## Explications

Il existe 4 zones internes liées à l'architecture interne de l'entreprise. 
Une zone "interne" qui contient les services suivants : un serveur DNS, un serveur SOA et un serveur Web. Ces services ne sont pas accessibles depuis l'extérieur de l'entreprise.
Une zone "utilisateurs" qui sert à connecter les employés/utilisateurs internes de l'entreprise à son réseau.
Une première zone "DMZ" qui contient les services suivants : un serveur Mail, un serveur Web et un serveur SOA. Ces services sont accessibles depuis l'extérieur de l'entreprise par n'importe quel utilisateur.
Une seconde zone "DMZ" qui contient uniquement la base de données liée au serveur Web interne et externe.

Un premier pare-feu est placé devant la zone des services internes afin de filtrer les requêtes par machine et vérifier que l'utilisateur fait bien partie de l'entreprise.

Un second pare-feu est placé devant la seconde DMZ contenant la base de données afin de s'assurer de l'accessibilité uniquement par les 2 serveurs Web.

Un troisième pare-feu est placé devant le second et la première DMZ. Celui-ci sert dans un premier temps à filtrer les requêtes sur les serveurs Web et Mail. Dans un second temps et si validées, il transmet les requêtes des serveurs Web/Mail au second pare-feu pour accéder à la base de données.