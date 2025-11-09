# museomix_azur_2025

- Thème : "Vivre une expérience sportive extrême"
- Lieu : Musée National du Sport - Nice
- Date : 07-09/11/2025


# Vivre plusieurs expériences extrêmes
- spéléo
- immersion -> photobooth / Borne photo

# Borne photo

L'idée est de permettre au visiteur.se de se mettre en situation de vivre une expérience sportive extrême (escalade, parachutisme, traversée de ravin sur une slack-line, pilote de formule 1, surf extrême...)
Il/elle commence par choisir le sport extrème, un modèle de pose sur un écran miroir ou une mise en situation (ex: traversée d'une slack-line à 10 cm du sol, escalade sécurisée par un enrouleur automatique...) est proposé  en lui donnant la possibilité de prendre la pause devant une borne photo actionnée par un accolyte.

L'image est ensuite envoyée à une ia générative avec un prompt adapté 


# Choix de l'IA
- [Fooocus](https://github.com/lllyasviel/Fooocus?tab=readme-ov-file#colab)  
    - permet grâce au système "Face Swap" de garder un visage et de l'intégrer dans une image générée. https://github.com/lllyasviel/Fooocus/discussions/2644
    - l'option PyraCanny permet également de garder la position du corps

En partant de la photo prise par un visiteur

![alt text](images/image.png)



![alt text](images/2.png)

![alt text](images/3125.png)

# lancement de foocus
- en cliquant sur le bouton Google Collab sur la page de [Fooocus](https://github.com/lllyasviel/Fooocus?tab=readme-ov-file#colab) on peut lancer un serveur Foocus et recupérer l'adresse de ce serveur.


# utilisation de l'API Foocus pour envoyer la photo et générer l'image
- pour connaitre les paramètres à utiliser pour l'envoi d'ne image, on peut s'inspirer de la page Foocus api sur https://github.com/mrhan1993/Fooocus-API?tab=readme-ov-file#run-with-replicate