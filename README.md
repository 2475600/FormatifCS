algorithme : AES | en mode CBC avec un remplissage PKCS7
la clé de chiffrement : CleSecrete123456
la façon dont le vecteur d'initialisation (IV) est généré et stocké : générer aléatoirement avec aes.GenerateIV();. Il est ensuite placer au debut des début des donner chiffrer. avant le texte chiffré. Ensuite l'ensemble est stocké en base 64 ont le vois avec :  return Convert.ToBase64String(array2);
