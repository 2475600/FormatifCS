algorithme : AES | en mode CBC avec un remplissage PKCS7
la clé de chiffrement : CleSecrete123456
la façon dont le vecteur d'initialisation (IV) est généré et stocké : générer aléatoirement avec aes.GenerateIV();. Il est ensuite placer au debut des début des donner chiffrer. avant le texte chiffré. Ensuite l'ensemble est stocké en base 64 ont le vois avec :  return Convert.ToBase64String(array2);
![image alt](https://github.com/2475600/FormatifCS/blob/f906a1d766f6bdeaa413d9a949eedb0ea802e98c/1.png)


b) Lancez CoffreNotes.exe pour qu'elle initialise sa base de données, puis localisez le fichier de base de données SQLite. Ouvrez-le avec DataGrip ou DB Browser for SQLite et affichez le contenu de la table des notes. ![image alt](https://github.com/2475600/FormatifCS/blob/90d01ccef718faf0f25b4eae49d4d1f3a19021e8/2.png)

c )le texte en clair obtenu : CODE-FORMATIF-4821 — Ne pas partager ce code.
Capture : ![image alt](https://github.com/2475600/FormatifCS/blob/d1f98e1c8d77f8e83a60eca0a3c9ff2d6158b764/3.png)
