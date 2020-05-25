# Le téléphone des Voisins

> malgré la distanciation physique, il est possible de s'engager et de rendre service!

> par l’expérience, la formation, l’information, nous augmentons nos capacités de Voisins!

**FOCUS **services à distance - thématiques:
- formations en ligne: aide aux devoirs, tutos musique, 
- discussions/activités en ligne: échanges linguistiques, préparation de plats, littéraire
- jeux en ligne

User Stories:

1) En tant que visiteur
   je peux prendre connaissance des services à distance proposés par l'application
   afin de choisir le service qui correspond à mes besoins
   Routing: proposal#index

2) En tant qu'utilisateur solidaire
   je peux proposer des créneaux horaires et des thématiques
   afin de partager mes disponibilités et mes intérêts
   Routing: proposal#new#create

3) En tant qu'utilisateur
   je peux choisir une thématique et réserver un créneau horaire 
   afin d'être mis en relation avec un utilisateur solidaire ayant les mêmes centres d'intérêts que moi
   Routing: booking#new#create


4) En tant qu'utilisateur solidaire
   je peux accepter, refuser ou proposer un autre créneau
   afin de valider ou non la réservation
   Routing booking#update

5) En tant qu'utilisateur
   je peux avoir accès à un tableau récapitulatif de mes rdvs solidaires
   afin de pouvoir les avoir en tête, les modifier, supprimer...
   Routing dashboard#index (booking)

6) En tant qu'utilisateur et utilisateur solidaire
   je peux être informé de mon rendez-vous solidaire et recevoir les informations nécessaires à la tenue de ce 
   rdv
   afin de réserver le créneau dans mon agenda et de recevoir les liens d'accès
   Routing: dashboard#show (bookings)


7) En tant qu'utilisateur,
   je peux voir l'étendue de mon réseau
   afin de garder contact et si je le souhaite reprogrammer un rdv avec ce voisin en direct
   Routing dashboard#index (user)
   
Nice to have) En tant qu'utilisateur
   je peux recevoir une notification
   afin de ne pas oublier mon rdv
  


Nice to have) En tant qu'utilisateur
   je peux chater avec mon voisin solidaire
   afin de commencer à prendre contact
   Routing ?




   





