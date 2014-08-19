Dans le but d'avoir le code le plus propre possible, voici les bonnes pratiques à avoir lors du développement de Inck

* Avoir un code propre
* Commenter
* Compléter l'UML
* Adapter ses balises HTML5 (\<nav>, \<article>)
* Avoir des titres de pages, des descriptions et un contenu variés de qualité
* Suivre les nouvelles normes des microdata http://schema.org/docs/gs.html
* Être parfait au niveau code pour le référencement

### Assetic

Afin de rester cohérent, voici la norme à respecter pour la compression des ressources : le fichier final (paramètre
__output__) doit être placé dans un dossier _type/compiled/bundle/directory_, et doit être nommé _view_.

Exemples pour le css (c'est bien sûr là même chose pour le js) :

|                    View                   |                 Output                 |
|:-----------------------------------------:|:--------------------------------------:|
| _InckCoreBundle:Default:index.html.twig_  | _css/compiled/core/default/index.css_  |
| _InckUserBundle:Security:login.html.twig_ | _css/compiled/user/security/login.css_ |
| _InckCoreBundle::layout.html.twig_        | _css/compiled/core/layout.css_         |
| _::base.html.twig_                        | _css/compiled/base.css_                |

Si vous avez besoin de compresser des ressources deux fois dans une seule vue, créez un dossier ayant le même nom que la
vue, et placez vos fichiers compressés dans ce dossier.

Par exemple, pour une vue _::base.html.twig_, au lieu d'avoir un fichier _base.css_, nous avons donc un dossier _base_.

|             Files              |            Output            |
|:------------------------------:|:----------------------------:|
| _lib1.min.css_, _lib2.min.css_ | _css/compiled/base/lib.css_  |
| _myfile1.css_, _myfile2.css_   | _css/compiled/base/main.css_ |