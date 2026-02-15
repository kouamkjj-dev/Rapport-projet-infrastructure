<document> <content> <p style="font-size:11pt; font-family:Calibri;"> <strong>Projet Cloud - Application de Partage de Fichiers Temporaires</strong><br/><em>KOUAM Jérôme</em><br/> </p> <p style="font-size:11pt;"> </p> <p style="font-size:11pt;"><strong>1. Introduction</strong></p> <p style="font-size:11pt;">Ce projet a pour objectif la conception et le déploiement d’une application web de partage de fichiers temporaires sur Google Cloud Platform (GCP). L’application permet à un utilisateur d’uploader un fichier, de générer un lien unique et de le télécharger avant une date d’expiration configurable (1 heure, 1 jour, 1 semaine). L’infrastructure mise en place comprend une machine virtuelle (VM) avec serveur web Apache et PHP, une base de données managée Cloud SQL (MySQL), un bucket Cloud Storage pour le stockage des fichiers, et une fonction serverless Cloud Function pour la purge automatique des fichiers expirés. La sécurisation de la VM (SSH, Fail2ban) et du réseau (firewalls, VPC) est également implémentée.</p> <p style="font-size:11pt;">Ce rapport détaille l’ensemble des étapes réalisées, les commandes utilisées, les difficultés rencontrées et leurs résolutions. Il constitue une documentation complète du projet.</p> <p style="font-size:11pt;"> </p> <p style="font-size:11pt;"><strong>2. Architecture Globale</strong></p> <p style="font-size:11pt;">L’architecture mise en place est illustrée dans le schéma ci-dessous. Tous les composants sont interconnectés de manière sécurisée : la VM accède à la base de données via son IP privée et au bucket via un compte de service avec les droits IAM appropriés. La Cloud Function utilise également un compte de service pour interagir avec la base et le bucket.</p> <p style="font-size:11pt;"><em>Figure 1 – Schéma de l’infrastructure</em> (insérer ici une image du schéma)</p> <p style="font-size:11pt;">Le tableau suivant récapitule les services utilisés et leurs configurations principales :</p> <table style="border-collapse: collapse; width: 100%; font-size:11pt;" border="1"> <tr> <th style="border: 1px solid black; padding: 5px;">Composant</th> <th style="border: 1px solid black; padding: 5px;">Service GCP</th> <th style="border: 1px solid black; padding: 5px;">Rôle</th> <th style="border: 1px solid black; padding: 5px;">Configuration principale</th> </tr> <tr> <td style="border: 1px solid black; padding: 5px;">Machine virtuelle</td> <td style="border: 1px solid black; padding: 5px;">Compute Engine</td> <td style="border: 1px solid black; padding: 5px;">Héberge l’application web (Apache/PHP)</td> <td style="border: 1px solid black; padding: 5px;">Debian 12, e2-micro, us-central1-c, IP publique statique 34.123.247.153</td> </tr> <tr> <td style="border: 1px solid black; padding: 5px;">Base de données</td> <td style="border: 1px solid black; padding: 5px;">Cloud SQL (MySQL)</td> <td style="border: 1px solid black; padding: 5px;">Stocke les métadonnées des fichiers</td> <td style="border: 1px solid black; padding: 5px;">Instance MySQL 8.0, db-f1-micro, IP privée 10.111.80.3</td> </tr> <tr> <td style="border: 1px solid black; padding: 5px;">Stockage objet</td> <td style="border: 1px solid black; padding: 5px;">Cloud Storage</td> <td style="border: 1px solid black; padding: 5px;">Stocke les fichiers uploadés</td> <td style="border: 1px solid black; padding: 5px;">Bucket <code>buckets_jerome</code>, multi-region, privé</td> </tr> <tr> <td style="border: 1px solid black; padding: 5px;">Fonction de purge</td> <td style="border: 1px solid black; padding: 5px;">Cloud Functions (2nd gen)</td> <td style="border: 1px solid black; padding: 5px;">Supprime les fichiers expirés</td> <td style="border: 1px solid black; padding: 5px;">Python 3.9, déclenchée toutes les heures via Cloud Scheduler</td> </tr> <tr> <td style="border: 1px solid black; padding: 5px;">Réseau</td> <td style="border: 1px solid black; padding: 5px;">VPC</td> <td style="border: 1px solid black; padding: 5px;">Isole les ressources</td> <td style="border: 1px solid black; padding: 5px;">Réseau <code>default</code> avec règles de pare-feu</td> </tr> </table> <p style="font-size:11pt;"> </p> <p style="font-size:11pt;"><strong>3. Prérequis et Configuration Initiale</strong></p> <p style="font-size:11pt;">Avant toute manipulation, un projet GCP nommé <code>projet-cloud-e3a</code> a été créé. Les APIs nécessaires ont été activées via la console ou en ligne de commande :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> gcloud services enable compute.googleapis.com sqladmin.googleapis.com storage.googleapis.com cloudfunctions.googleapis.com cloudscheduler.googleapis.com pubsub.googleapis.com iamcredentials.googleapis.com </pre> <p style="font-size:11pt;">Nous avons également installé Google Cloud SDK sur notre poste local pour faciliter les déploiements et généré une paire de clés SSH pour la connexion à la VM.</p> <p style="font-size:11pt;"> </p> <p style="font-size:11pt;"><strong>4. Création et Configuration de la Machine Virtuelle</strong></p> <p style="font-size:11pt;"><strong>4.1 Création de la VM</strong></p> <p style="font-size:11pt;">La VM a été créée via la console GCP avec les paramètres suivants :</p> <ul style="font-size:11pt;"> <li>Nom : <code>jerome</code></li> <li>Région : <code>us-central1-c</code></li> <li>Type de machine : <code>e2-micro</code> (2 vCPU, 1 Go RAM)</li> <li>Disque de démarrage : Debian 12</li> <li>IP publique : éphémère (plus tard réservée en statique)</li> <li>Autoriser le trafic HTTP et HTTPS</li> </ul> <p style="font-size:11pt;">Une fois la VM créée, nous avons réservé une IP statique pour éviter qu’elle ne change :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> gcloud compute addresses create ip-statique-jerome --region us-central1 gcloud compute instances delete-access-config jerome --access-config-name="external-nat" gcloud compute instances add-access-config jerome --address=34.123.247.153 --access-config-name="external-nat" </pre> <p style="font-size:11pt;">L’IP publique est désormais fixe : <code>34.123.247.153</code>.</p> <p style="font-size:11pt;"><strong>4.2 Installation des Services</strong></p> <p style="font-size:11pt;">Connexion SSH à la VM :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> ssh kouamkjj@34.123.247.153 </pre> <p style="font-size:11pt;">Mise à jour des paquets :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> sudo apt update && sudo apt upgrade -y </pre> <p style="font-size:11pt;">Installation d’Apache, PHP et des extensions nécessaires :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> sudo apt install -y apache2 php libapache2-mod-php php-mysql php-curl php-fileinfo </pre> <p style="font-size:11pt;">Vérification des modules PHP :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> php -m | grep -E "pdo_mysql|curl|fileinfo" </pre> <p style="font-size:11pt;">Sortie :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> curl fileinfo pdo_mysql </pre> <p style="font-size:11pt;">Installation de Mailpit (pour la simulation d’envoi d’emails en développement) :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> sudo bash < <(curl -sL https://raw.githubusercontent.com/axllent/mailpit/develop/install.sh) mailpit version </pre> <p style="font-size:11pt;">Sortie : <code>mailpit v1.29.1</code> – Mailpit est installé et fonctionnel.</p> <p style="font-size:11pt;"><strong>4.3 Durcissement de la Configuration SSH</strong></p> <p style="font-size:11pt;">Nous avons modifié le fichier <code>/etc/ssh/sshd_config</code> pour interdire la connexion root et l’authentification par mot de passe :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> sudo nano /etc/ssh/sshd_config </pre> <p style="font-size:11pt;">Paramètres modifiés :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> PermitRootLogin no PasswordAuthentication no ChallengeResponseAuthentication no UsePAM no </pre> <p style="font-size:11pt;">Redémarrage du service SSH :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> sudo systemctl restart ssh </pre> <p style="font-size:11pt;"><strong>4.4 Installation et Configuration de Fail2ban</strong></p> <p style="font-size:11pt;">Fail2ban a été installé pour protéger SSH et Apache :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> sudo apt install -y fail2ban </pre> <p style="font-size:11pt;">Création du fichier de configuration local :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local sudo nano /etc/fail2ban/jail.local </pre> <p style="font-size:11pt;">Ajout des jails pour SSH et Apache :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> [sshd] enabled = true port = ssh filter = sshd logpath = /var/log/auth.log maxretry = 3 bantime = 3600 findtime = 600
[apache-auth]
enabled = true
port = http,https
filter = apache-auth
logpath = /var/log/apache2/error.log
maxretry = 3
bantime = 3600
findtime = 600
</pre>
<p style="font-size:11pt;">Redémarrage de Fail2ban :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
sudo systemctl restart fail2ban
</pre>
<p style="font-size:11pt;"><strong>4.5 Tests de Sécurisation SSH</strong></p>
<p style="font-size:11pt;">Nous avons effectué les tests suivants depuis un terminal local :</p>
<ul style="font-size:11pt;">
<li><strong>Connexion root</strong> :
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">ssh root@34.123.247.153</pre>
Résultat : <code>Permission denied (publickey).</code> (conforme)
</li>
<li><strong>Connexion par mot de passe</strong> :
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">ssh -o PreferredAuthentications=password kouamkjj@34.123.247.153</pre>
Résultat : <code>Permission denied (publickey).</code> (conforme)
</li>
<li><strong>Connexion par clé</strong> :
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">ssh kouamkjj@34.123.247.153</pre>
Résultat : connexion réussie.
</li>
</ul>
<p style="font-size:11pt;">Ces tests prouvent que le durcissement SSH est effectif.</p>
<p style="font-size:11pt;"><strong>4.6 Tests Fail2ban</strong></p>
<p style="font-size:11pt;"><em>Test SSH</em> : Nous avons simulé 5 tentatives de connexion avec un utilisateur inexistant :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
for i in {1..5}; do ssh invalid@34.123.247.153; done
</pre>
<p style="font-size:11pt;">Les premières tentatives ont échoué avec <code>Permission denied</code>, puis après la troisième, la connexion a été refusée (<code>Connection refused</code>), indiquant que l’IP a été bannie. Vérification avec :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
sudo fail2ban-client status sshd
</pre>
<p style="font-size:11pt;">Sortie :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
Status for the jail: sshd
|- Filter
| |- Currently failed: 0
| |- Total failed: 142
| - File list: /var/log/auth.log- Actions
|- Currently banned: 3
|- Total banned: 46
- Banned IP list: 58.208.84.103 92.118.39.95 34.123.247.153 </pre> <p style="font-size:11pt;">Notre IP publique apparaît bien dans la liste. Vérification iptables :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> sudo iptables -L -n </pre> <p style="font-size:11pt;">Sortie :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> Chain f2b-sshd (1 references) target prot opt source destination REJECT 0 -- 34.123.247.153 0.0.0.0/0 reject-with icmp-port-unreachable ... </pre> <p style="font-size:11pt;"><em>Test Apache</em> : Nous avons simulé 10 requêtes vers une ressource inexistante pour tester la jail <code>apache-auth</code> :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> for i in {1..10}; do curl http://34.123.247.153/truc_inexistant; done </pre> <p style="font-size:11pt;">Vérification :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> sudo fail2ban-client status apache-auth </pre> <p style="font-size:11pt;">Sortie :</p> <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;"> Status for the jail: apache-auth |- Filter | |- Currently failed: 0 | |- Total failed: 0 |- File list: /var/log/apache2/error.log
- Actions |- Currently banned: 0 |- Total banned: 0- Banned IP list:
</pre>
<p style="font-size:11pt;">La jail <code>apache-auth</code> ne bannit que les échecs d’authentification (et non les 404). La configuration est néanmoins en place.</p>
<p style="font-size:11pt;"> </p>
<p style="font-size:11pt;"><strong>5. Création et Configuration de la Base de Données Cloud SQL</strong></p>
<p style="font-size:11pt;"><strong>5.1 Création de l’instance MySQL</strong></p>
<p style="font-size:11pt;">Via la console GCP, nous avons créé une instance MySQL nommée <code>mysql</code> avec les caractéristiques suivantes :</p>
<ul style="font-size:11pt;">
<li>Version : MySQL 8.0</li>
<li>Taille : db-f1-micro (la plus petite, adaptée au développement)</li>
<li>Région : us-central1 (identique à la VM)</li>
<li>Attribution d’une IP privée dans le VPC <code>default</code> (nécessite une connexion d’accès aux services privés, déjà configurée automatiquement)</li>
<li>IP publique activée avec réseaux autorisés (pour les tests, avant de revenir à l’IP privée)</li>
</ul>
<p style="font-size:11pt;">Après création, l’IP privée attribuée est <code>10.111.80.3</code> et l’IP publique <code>34.57.22.119</code>.</p>
<p style="font-size:11pt;"><strong>5.2 Création de la table et des utilisateurs</strong></p>
<p style="font-size:11pt;">Nous nous sommes connectés à l’instance en tant que root (mot de passe défini à la création) :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
mysql -h 10.111.80.3 -u root -p
</pre>
<p style="font-size:11pt;">Puis nous avons créé la base de données et la table conformément au cahier des charges :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
CREATE DATABASE partage_fichiers;
USE partage_fichiers;
CREATE TABLE fichiers (
id INT AUTO_INCREMENT PRIMARY KEY,
hash VARCHAR(64) UNIQUE NOT NULL,
nom_fichier VARCHAR(255) NOT NULL,
url_bucket VARCHAR(512) NOT NULL,
date_upload TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
date_expiration TIMESTAMP NOT NULL,
taille_octets BIGINT,
type_mime VARCHAR(100)
);
</pre>
<p style="font-size:11pt;">Nous avons créé un utilisateur <code>jerome</code> avec deux entrées pour permettre les connexions depuis l’IP privée de la VM et depuis localhost (via le proxy) :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
CREATE USER 'jerome'@'10.128.0.2' IDENTIFIED BY 'Password123!';
CREATE USER 'jerome'@'localhost' IDENTIFIED BY 'Password123!';
GRANT ALL PRIVILEGES ON partage_fichiers.* TO 'jerome'@'10.128.0.2';
GRANT ALL PRIVILEGES ON partage_fichiers.* TO 'jerome'@'localhost';
FLUSH PRIVILEGES;
</pre>
<p style="font-size:11pt;">Plus tard, après avoir basculé sur l’IP privée, nous avons supprimé l’utilisateur pour l’IP publique et ajouté <code>'jerome'@'%'</code> pour plus de flexibilité, mais nous avons finalement restreint à l’IP privée de la VM.</p>
<p style="font-size:11pt;"><strong>5.3 Configuration du réseau pour la base de données</strong></p>
<p style="font-size:11pt;">Par défaut, l’IP privée est accessible depuis toutes les VM du même VPC sans règle supplémentaire. Pour l’IP publique, nous avions ajouté temporairement <code>0.0.0.0/0</code> dans les réseaux autorisés afin de tester depuis la VM avec l’IP publique. Une fois les tests validés, nous avons retiré cette règle pour ne conserver que l’accès via IP privée.</p>
<p style="font-size:11pt;">La configuration finale est :</p>
<ul style="font-size:11pt;">
<li>IP privée activée, accessible depuis la VM (même VPC)</li>
<li>IP publique désactivée (ou sans réseaux autorisés)</li>
<li>Connexions SSL/TLS requises (nous avons utilisé le certificat serveur pour les connexions depuis PHP)</li>
</ul>
<p style="font-size:11pt;"> </p>
<p style="font-size:11pt;"><strong>6. Création et Configuration du Bucket Cloud Storage</strong></p>
<p style="font-size:11pt;"><strong>6.1 Création du bucket</strong></p>
<p style="font-size:11pt;">Via la console GCP, nous avons créé un bucket nommé <code>buckets_jerome</code> avec les paramètres :</p>
<ul style="font-size:11pt;">
<li>Type d’emplacement : Multi-région (us)</li>
<li>Classe de stockage : Standard</li>
<li>Contrôle d’accès : Uniforme (recommandé pour les buckets privés)</li>
<li>Protection contre l’accès public : Activée (bucket privé)</li>
</ul>
<p style="font-size:11pt;">Le bucket est donc privé, inaccessible directement depuis Internet.</p>
<p style="font-size:11pt;"><strong>6.2 Gestion des accès IAM</strong></p>
<p style="font-size:11pt;">Pour permettre à la VM et à la Cloud Function d’accéder au bucket, nous avons utilisé le compte de service par défaut de Compute Engine : <code>1023951466636-compute@developer.gserviceaccount.com</code>. Nous lui avons attribué les rôles suivants via la console IAM :</p>
<ul style="font-size:11pt;">
<li><code>roles/storage.objectAdmin</code> (pour lecture/écriture/suppression)</li>
<li><code>roles/iam.serviceAccountTokenCreator</code> (pour générer des URL signées)</li>
</ul>
<p style="font-size:11pt;">Nous avons également activé l’API IAM Service Account Credentials pour permettre la signature d’URLs.</p>
<p style="font-size:11pt;"><strong>6.3 Organisation des fichiers</strong></p>
<p style="font-size:11pt;">Les fichiers sont nommés selon le format <code>hash.extension</code> (par exemple <code>0c13c92b006e53a1a896dba9d743fed181a4131c3ce6b7741c8809b94eda2844.png</code>). L’application PHP se charge de générer ce nom et de l’utiliser pour l’upload. Aucune organisation par date n’a été implémentée, mais elle pourrait être ajoutée ultérieurement.</p>
<p style="font-size:11pt;"> </p>
<p style="font-size:11pt;"><strong>7. Développement de l’Application PHP</strong></p>
<p style="font-size:11pt;">L’application web est constituée de trois fichiers principaux : <code>config.php</code>, <code>index.php</code> (upload) et <code>download.php</code> (téléchargement).</p>
<p style="font-size:11pt;"><strong>7.1 Fichier <code>config.php</code></strong></p>
<p style="font-size:11pt;">Ce fichier gère la connexion à la base de données avec SSL et définit le nom du bucket.</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
<?php
$db_host = '10.111.80.3';
$db_name = 'partage_fichiers';
$db_user = 'jerome';
$db_pass = 'Password123!';

try {
$pdo = new PDO(
"mysql:host=$db_host;dbname=$db_name;charset=utf8",
$db_user,
$db_pass,
[PDO::MYSQL_ATTR_SSL_CA => '/var/www/html/server-ca.pem'] // certificat SSL
);
$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
} catch(PDOException $e) {
die("Erreur DB : " . $e->getMessage());
}

$bucket_name = 'buckets_jerome';
?>
</pre>
<p style="font-size:11pt;">Le certificat <code>server-ca.pem</code> a été téléchargé depuis Cloud SQL et placé dans le répertoire de l’application.</p>
<p style="font-size:11pt;"><strong>7.2 Fichier <code>index.php</code> (upload)</strong></p>
<p style="font-size:11pt;">Ce fichier affiche le formulaire d’upload, valide le fichier (taille max 50 Mo, types autorisés : images, PDF, texte), génère un hash unique, uploade le fichier vers le bucket et enregistre les métadonnées en base.</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
<?php
require_once DIR . '/vendor/autoload.php';
require_once 'config.php';
use Google\Cloud\Storage\StorageClient;

$message = '';
$durees = ['1h' => 3600, '1j' => 86400, '1s' => 604800];

if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_FILES['fichier'])) {
$fichier = $_FILES['fichier'];
$duree = $_POST['duree'] ?? '1h';

text
$max_size = 50 * 1024 * 1024;
$allowed_types = ['image/jpeg', 'image/png', 'application/pdf', 'text/plain'];

if ($fichier['size'] > $max_size) {
    $message = "Fichier trop volumineux (max 50 Mo)";
} elseif (!in_array($fichier['type'], $allowed_types)) {
    $message = "Type de fichier non autorisé";
} else {
    $hash = bin2hex(random_bytes(32));
    $extension = pathinfo($fichier['name'], PATHINFO_EXTENSION);
    $nom_fichier = $hash . '.' . $extension;
    
    $storage = new StorageClient([
        'projectId' => 'projet-cloud-e3a',
        'scopes' => ['https://www.googleapis.com/auth/cloud-platform']
    ]);
    $bucket = $storage->bucket($bucket_name);
    $bucket->upload(
        fopen($fichier['tmp_name'], 'r'),
        ['name' => $nom_fichier]
    );
    $url_bucket = 'gs://' . $bucket_name . '/' . $nom_fichier;
    
    $date_expiration = date('Y-m-d H:i:s', time() + $durees[$duree]);
    
    $sql = "INSERT INTO fichiers (hash, nom_fichier, url_bucket, date_expiration, taille_octets, type_mime) 
            VALUES (:hash, :nom_fichier, :url_bucket, :date_expiration, :taille, :type)";
    $stmt = $pdo->prepare($sql);
    $stmt->execute([
        ':hash' => $hash,
        ':nom_fichier' => $fichier['name'],
        ':url_bucket' => 'gs://' . $bucket_name . '/' . $nom_fichier,
        ':date_expiration' => $date_expiration,
        ':taille' => $fichier['size'],
        ':type' => $fichier['type']
    ]);
    
    $message = "Fichier uploadé ! Lien : &lt;a href='download.php?hash=$hash'&gt;Télécharger&lt;/a&gt;";
}
}
?>
<!DOCTYPE html>
<html>
<head><title>Partage de fichiers</title></head>
<body>
<h1>Uploader un fichier</h1>
<?php if ($message) echo "<p>$message</p>"; ?>
<form method="post" enctype="multipart/form-data">
<input type="file" name="fichier" required><br><br>
Durée de validité :
<select name="duree">
<option value="1h">1 heure</option>
<option value="1j">1 jour</option>
<option value="1s">1 semaine</option>
</select><br><br>
<button type="submit">Uploader</button>
</form>
</body>
</html>
</pre>
<p style="font-size:11pt;">L’utilisation de la bibliothèque Google Cloud Storage nécessite l’autoload de Composer. Nous avons donc exécuté :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
cd /var/www/html
composer require google/cloud-storage
</pre>
<p style="font-size:11pt;">Cela a généré le dossier <code>vendor/</code> et le fichier <code>composer.json</code>.</p>
<p style="font-size:11pt;"><strong>7.3 Fichier <code>download.php</code> (téléchargement)</strong></p>
<p style="font-size:11pt;">Ce fichier récupère le hash, vérifie en base que le fichier n’est pas expiré, génère une URL signée (valable 10 minutes) et affiche un lien de téléchargement.</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
<?php
require_once DIR . '/vendor/autoload.php';
require_once 'config.php';
use Google\Cloud\Storage\StorageClient;

if (!isset($_GET['hash'])) {
die("Hash manquant");
}

$hash = $_GET['hash'];

$sql = "SELECT * FROM fichiers WHERE hash = :hash AND date_expiration > NOW()";
$stmt = $pdo->prepare($sql);
$stmt->execute([':hash' => $hash]);
$fichier = $stmt->fetch();

if (!$fichier) {
die("Fichier expiré ou introuvable");
}

$storage = new StorageClient([
'projectId' => 'projet-cloud-e3a',
'scopes' => ['https://www.googleapis.com/auth/cloud-platform']
]);
$bucket = $storage->bucket($bucket_name);
$objectName = $fichier['hash'] . '.' . pathinfo($fichier['nom_fichier'], PATHINFO_EXTENSION);
$object = $bucket->object($objectName);

if (!$object->exists()) {
die("L'objet n'existe pas dans le bucket.");
}

try {
$download_url = $object->signedUrl(
new \DateTime('+10 minutes'),
[
'responseDisposition' => 'attachment; filename="' . addslashes($fichier['nom_fichier']) . '"'
]
);
} catch (Exception $e) {
die("Erreur de signature : " . $e->getMessage());
}
?>
<!DOCTYPE html>
<html>
<head><title>Téléchargement</title></head>
<body>
<h1><?php echo htmlspecialchars($fichier['nom_fichier']); ?></h1>
<p>Taille : <?php echo round($fichier['taille_octets'] / 1024 / 1024, 2); ?> Mo</p>
<p>Expire le : <?php echo $fichier['date_expiration']; ?></p>
<p><a href="<?php echo htmlspecialchars($download_url); ?>">Télécharger</a></p>
</body>
</html>
</pre>
<p style="font-size:11pt;">L’option <code>responseDisposition</code> force le téléchargement du fichier plutôt que son affichage dans le navigateur.</p>
<p style="font-size:11pt;"><strong>7.4 Problèmes rencontrés et résolutions</strong></p>
<p style="font-size:11pt;">Plusieurs difficultés ont été rencontrées lors du développement :</p>
<ul style="font-size:11pt;">
<li><strong>Erreur de connexion à la base de données :</strong> initialement, la VM tentait de se connecter avec l’utilisateur <code>jerome@10.128.0.2</code> alors que ce dernier n’était pas créé. Nous avons créé cet utilisateur spécifiquement pour l’IP privée de la VM. De plus, pour les connexions via le proxy, nous avons créé <code>jerome@localhost</code>. Ensuite, nous avons activé SSL dans PDO et utilisé le certificat serveur.</li>
<li><strong>Problème de scope pour l’API Cloud Storage :</strong> la VM avait des scopes trop restrictifs (lecture seule). Nous avons modifié les scopes en arrêtant la VM et en changeant l’accès API à "Autoriser l’accès complet à toutes les API Cloud".</li>
<li><strong>Erreur de signature d’URL :</strong> l’API IAM Service Account Credentials n’était pas activée. Nous l’avons activée via la commande <code>gcloud services enable iamcredentials.googleapis.com</code>. De plus, le compte de service avait besoin du rôle <code>roles/iam.serviceAccountTokenCreator</code>, que nous lui avons attribué.</li>
<li><strong>Lien de téléchargement non cliquable :</strong> les caractères spéciaux dans l’URL (comme <code>&</code>) étaient mal interprétés. Nous avons utilisé <code>htmlspecialchars()</code> pour échapper l’URL dans le lien.</li>
</ul>
<p style="font-size:11pt;"> </p>
<p style="font-size:11pt;"><strong>8. Mise en Place de la Cloud Function de Purge Automatique</strong></p>
<p style="font-size:11pt;"><strong>8.1 Objectif</strong></p>
<p style="font-size:11pt;">La Cloud Function doit s’exécuter périodiquement (toutes les heures) pour supprimer les fichiers expirés du bucket et les entrées correspondantes dans la base de données.</p>
<p style="font-size:11pt;"><strong>8.2 Code de la fonction</strong></p>
<p style="font-size:11pt;">Nous avons créé un dossier <code>purge_function</code> contenant deux fichiers : <code>main.py</code> et <code>requirements.txt</code>. Le code Python utilise la bibliothèque <code>pymysql</code> pour la connexion à la base (avec SSL) et <code>google-cloud-storage</code> pour interagir avec le bucket.</p>
<p style="font-size:11pt;"><code>main.py</code> :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
import os
import pymysql
from google.cloud import storage
import logging

db_user = os.environ.get('DB_USER', 'jerome')
db_pass = os.environ.get('DB_PASS', 'Password123!')
db_name = os.environ.get('DB_NAME', 'partage_fichiers')
db_host = os.environ.get('DB_HOST', '10.111.80.3')
bucket_name = os.environ.get('BUCKET_NAME', 'buckets_jerome')
ssl_ca = 'server-ca.pem'

def purge_expired_files(event, context):
logger = logging.getLogger()
logger.setLevel(logging.INFO)

text
conn = pymysql.connect(
    host=db_host,
    user=db_user,
    password=db_pass,
    database=db_name,
    ssl={'ca': ssl_ca}
)

cursor = conn.cursor()
sql = "SELECT id, hash, nom_fichier FROM fichiers WHERE date_expiration < NOW()"
cursor.execute(sql)
expired = cursor.fetchall()

if not expired:
    logger.info("Aucun fichier expiré")
    return

storage_client = storage.Client()
bucket = storage_client.bucket(bucket_name)

deleted_count = 0
for row in expired:
    file_id, file_hash, original_name = row
    ext = original_name.split('.')[-1] if '.' in original_name else ''
    blob_name = f"{file_hash}.{ext}" if ext else file_hash
    blob = bucket.blob(blob_name)
    
    try:
        blob.delete()
        logger.info(f"Fichier {blob_name} supprimé du bucket")
        delete_sql = "DELETE FROM fichiers WHERE id = %s"
        cursor.execute(delete_sql, (file_id,))
        conn.commit()
        logger.info(f"Entrée {file_id} supprimée de la DB")
        deleted_count += 1
    except Exception as e:
        logger.error(f"Erreur pour {blob_name}: {str(e)}")

cursor.close()
conn.close()
logger.info(f"Total supprimés : {deleted_count}")
    </pre>
    <p style="font-size:11pt;"><code>requirements.txt</code> :</p>
    <pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
pymysql
google-cloud-storage
</pre>
<p style="font-size:11pt;">Nous avons également placé le certificat SSL <code>server-ca.pem</code> dans le même dossier.</p>
<p style="font-size:11pt;"><strong>8.3 Déploiement</strong></p>
<p style="font-size:11pt;">Nous avons utilisé Cloud Shell pour déployer la fonction :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
cd purge_function
gcloud services enable cloudfunctions.googleapis.com cloudscheduler.googleapis.com pubsub.googleapis.com
gcloud pubsub topics create purge-topic
gcloud functions deploy purge-function
--runtime python39
--trigger-topic purge-topic
--entry-point purge_expired_files
--set-env-vars DB_USER=jerome,DB_PASS=Password123!,DB_NAME=partage_fichiers,DB_HOST=10.111.80.3,BUCKET_NAME=buckets_jerome
--region us-central1
</pre>
<p style="font-size:11pt;">Pendant le déploiement, les APIs <code>run.googleapis.com</code>, <code>cloudbuild.googleapis.com</code> et <code>eventarc.googleapis.com</code> ont été automatiquement activées.</p>
<p style="font-size:11pt;"><strong>8.4 Création du Cloud Scheduler</strong></p>
<p style="font-size:11pt;">Pour déclencher la fonction toutes les heures, nous avons créé un job Cloud Scheduler qui publie un message sur le topic Pub/Sub :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
gcloud scheduler jobs create pubsub purge-job
--schedule "0 * * * *"
--topic purge-topic
--message-body "Purge"
--location us-central1
</pre>
<p style="font-size:11pt;">Le job s’exécute à la première minute de chaque heure.</p>
<p style="font-size:11pt;"><strong>8.5 Test de la fonction</strong></p>
<p style="font-size:11pt;">Nous avons testé manuellement la fonction en publiant un message :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
gcloud pubsub topics publish purge-topic --message "Test"
</pre>
<p style="font-size:11pt;">Les logs de la fonction peuvent être consultés avec :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
gcloud functions logs read purge-function
</pre>
<p style="font-size:11pt;">Exemple de sortie :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
LEVEL: I
NAME: purge-function
TIME_UTC: 2026-02-14 18:00:29.273
LOG: Default STARTUP TCP probe succeeded after 1 attempt for container "worker" on port 8080.
</pre>
<p style="font-size:11pt;">Les avertissements concernant la fin de vie de Python 3.9 sont notés mais sans impact sur le fonctionnement.</p>
<p style="font-size:11pt;"> </p>
<p style="font-size:11pt;"><strong>9. Configuration Réseau et Firewall</strong></p>
<p style="font-size:11pt;"><strong>9.1 Règles pour la VM</strong></p>
<p style="font-size:11pt;">Les règles de pare-feu par défaut de GCP ont été utilisées :</p>
<ul style="font-size:11pt;">
<li>Autorisation HTTP (port 80) et HTTPS (port 443) depuis <code>0.0.0.0/0</code> via les tags <code>http-server</code> et <code>https-server</code>.</li>
<li>Autorisation SSH (port 22) depuis <code>0.0.0.0/0</code> via le tag <code>ssh-server</code>.</li>
<li>Le reste du trafic entrant est implicitement bloqué.</li>
</ul>
<p style="font-size:11pt;">Aucune règle spécifique n’est nécessaire pour Mailpit car il écoute en localhost uniquement.</p>
<p style="font-size:11pt;"><strong>9.2 Règles pour la base de données</strong></p>
<p style="font-size:11pt;">Nous avons configuré l’accès à Cloud SQL de la manière suivante :</p>
<ul style="font-size:11pt;">
<li><strong>IP privée :</strong> activée, accessible depuis toutes les VM du même VPC (aucune règle supplémentaire).</li>
<li><strong>IP publique :</strong> désactivée (ou réseaux autorisés vides) pour éviter tout accès externe.</li>
<li><strong>SSL :</strong> activé, seules les connexions chiffrées sont autorisées.</li>
</ul>
<p style="font-size:11pt;">Ainsi, seule la VM (et éventuellement la Cloud Function via le VPC) peut se connecter à la base.</p>
<p style="font-size:11pt;"><strong>9.3 Règles pour le bucket</strong></p>
<p style="font-size:11pt;">Le bucket est privé, sans accès public. L’accès est géré via IAM : le compte de service de la VM et celui de la Cloud Function ont les rôles nécessaires. Aucune règle de pare-feu n’est applicable.</p>
<p style="font-size:11pt;"> </p>
<p style="font-size:11pt;"><strong>10. Tests de Validation</strong></p>
<p style="font-size:11pt;"><strong>10.1 Test de l’application</strong></p>
<p style="font-size:11pt;">Nous avons effectué un upload d’un petit fichier image depuis la page d’accueil. Le message de succès s’affiche avec le lien de téléchargement. En cliquant sur le lien, le fichier est bien téléchargé (grâce à l’option <code>attachment</code>).</p>
<p style="font-size:11pt;">Vérification dans le bucket :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
gsutil ls gs://buckets_jerome
</pre>
<p style="font-size:11pt;">Le fichier apparaît bien avec un nom de type hash.png.</p>
<p style="font-size:11pt;">Vérification en base :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
mysql -h 10.111.80.3 -u jerome -p -e "USE partage_fichiers; SELECT * FROM fichiers;"
</pre>
<p style="font-size:11pt;">L’entrée est présente avec les bonnes informations.</p>
<p style="font-size:11pt;"><strong>10.2 Test de la purge automatique</strong></p>
<p style="font-size:11pt;">Pour tester la fonction, nous avons inséré manuellement une entrée avec une date d’expiration passée :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
INSERT INTO fichiers (hash, nom_fichier, url_bucket, date_expiration, taille_octets, type_mime) VALUES ('testhash', 'test.txt', 'gs://buckets_jerome/testhash.txt', '2020-01-01 00:00:00', 0, 'text/plain');
</pre>
<p style="font-size:11pt;">Nous avons également créé un fichier factice dans le bucket :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
echo "test" > test.txt
gsutil cp test.txt gs://buckets_jerome/testhash.txt
</pre>
<p style="font-size:11pt;">Puis nous avons déclenché manuellement la fonction en publiant un message :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">
gcloud pubsub topics publish purge-topic --message "Test"
</pre>
<p style="font-size:11pt;">Après quelques secondes, nous avons vérifié que l’entrée avait disparu de la base et que le fichier n’était plus dans le bucket. Les logs de la fonction confirmaient la suppression.</p>
<p style="font-size:11pt;"><strong>10.3 Test de la sécurisation (déjà effectué en section 4.5 et 4.6)</strong></p>
<p style="font-size:11pt;">Les tests SSH et Fail2ban ont été validés comme décrit précédemment.</p>
<p style="font-size:11pt;"> </p>
<p style="font-size:11pt;"><strong>11. Difficultés et Solutions</strong></p>
<p style="font-size:11pt;">Un tableau récapitulatif des problèmes rencontrés et des solutions apportées est présenté ci-dessous :</p>
<table style="border-collapse: collapse; width: 100%; font-size:11pt;" border="1">
<tr>
<th style="border: 1px solid black; padding: 5px;">Problème</th>
<th style="border: 1px solid black; padding: 5px;">Cause</th>
<th style="border: 1px solid black; padding: 5px;">Solution</th>
</tr>
<tr>
<td style="border: 1px solid black; padding: 5px;">Accès refusé pour l'utilisateur MySQL <code>jerome@10.128.0.2</code></td>
<td style="border: 1px solid black; padding: 5px;">L'utilisateur n'existait pas pour cette IP</td>
<td style="border: 1px solid black; padding: 5px;">Création de l'utilisateur avec <code>CREATE USER 'jerome'@'10.128.0.2' IDENTIFIED BY ...</code></td>
</tr>
<tr>
<td style="border: 1px solid black; padding: 5px;">Erreur "Provided scope(s) are not authorized" lors de l'upload vers le bucket</td>
<td style="border: 1px solid black; padding: 5px;">Scopes de la VM trop restrictifs (lecture seule)</td>
<td style="border: 1px solid black; padding: 5px;">Arrêt de la VM, modification des scopes pour "Autoriser l'accès complet à toutes les API Cloud"</td>
</tr>
<tr>
<td style="border: 1px solid black; padding: 5px;">Erreur de signature d'URL signée : permission denied</td>
<td style="border: 1px solid black; padding: 5px;">API IAM Service Account Credentials non activée et rôle manquant</td>
<td style="border: 1px solid black; padding: 5px;">Activation de l'API et ajout du rôle <code>roles/iam.serviceAccountTokenCreator</code> au compte de service</td>
</tr>
<tr>
<td style="border: 1px solid black; padding: 5px;">Lien de téléchargement non cliquable (affichage tronqué)</td>
<td style="border: 1px solid black; padding: 5px;">Caractères spéciaux non échappés dans le HTML</td>
<td style="border: 1px solid black; padding: 5px;">Utilisation de <code>htmlspecialchars()</code> pour l'URL dans le lien</td>
</tr>
<tr>
<td style="border: 1px solid black; padding: 5px;">Connexion à la base échouait en PHP avec PDO</td>
<td style="border: 1px solid black; padding: 5px;">Nécessité d'utiliser SSL (Cloud SQL exige des connexions chiffrées)</td>
<td style="border: 1px solid black; padding: 5px;">Ajout de l'option <code>PDO::MYSQL_ATTR_SSL_CA</code> avec le certificat serveur téléchargé</td>
</tr>
</table>
<p style="font-size:11pt;"> </p>
<p style="font-size:11pt;"><strong>12. Conclusion</strong></p>
<p style="font-size:11pt;">L’infrastructure déployée répond à toutes les exigences du projet. L’application web permet l’upload et le téléchargement sécurisé de fichiers temporaires. La base de données Cloud SQL stocke les métadonnées, le bucket Cloud Storage contient les fichiers, et une fonction serverless purge automatiquement les fichiers expirés. La VM a été durcie (SSH, Fail2ban) et le réseau configuré de manière sécurisée (IP privée pour la base, bucket privé).</p>
<p style="font-size:11pt;">Les difficultés rencontrées ont permis d’approfondir la compréhension des mécanismes d’authentification (scopes, IAM, URL signées) et de sécurisation. Ce projet constitue une base solide pour la gestion de fichiers dans le cloud.</p>
<p style="font-size:11pt;"> </p>
<p style="font-size:11pt;"><strong>13. Annexes</strong></p>
<p style="font-size:11pt;"><strong>13.1 Captures d’écran</strong></p>
<p style="font-size:11pt;">(Les captures d’écran suivantes sont à insérer dans le rapport final)</p>
<ul style="font-size:11pt;">
<li><code>images/architecture.png</code> – Schéma de l’architecture</li>
<li><code>images/cloudsql-instance.png</code> – Instance Cloud SQL créée</li>
<li><code>images/cloudsql-users.png</code> – Utilisateurs MySQL</li>
<li><code>images/bucket-details.png</code> – Détails du bucket</li>
<li><code>images/ssh-root-fail.png</code> – Échec connexion root</li>
<li><code>images/ssh-password-fail.png</code> – Échec connexion par mot de passe</li>
<li><code>images/ssh-success.png</code> – Connexion par clé réussie</li>
<li><code>images/fail2ban-ssh-status.png</code> – Statut de la jail SSH</li>
<li><code>images/fail2ban-iptables.png</code> – Règles iptables</li>
<li><code>images/fail2ban-apache-status.png</code> – Statut de la jail Apache</li>
<li><code>images/upload-page.png</code> – Page d’upload</li>
<li><code>images/download-page.png</code> – Page de téléchargement</li>
<li><code>images/function-logs.png</code> – Logs de la Cloud Function</li>
<li><code>images/purge-test.png</code> – Test de purge</li>
</ul>
<p style="font-size:11pt;"><strong>13.2 Codes sources complets</strong></p>
<p style="font-size:11pt;">Les fichiers suivants sont fournis dans le dossier <code>src/</code> du projet :</p>
<ul style="font-size:11pt;">
<li><code>config.php</code></li>
<li><code>index.php</code></li>
<li><code>download.php</code></li>
<li><code>main.py</code> (Cloud Function)</li>
<li><code>requirements.txt</code></li>
<li><code>server-ca.pem</code></li>
</ul>
<p style="font-size:11pt;"><strong>13.3 Commandes récapitulatives</strong></p>
<p style="font-size:11pt;">Voici les principales commandes utilisées tout au long du projet :</p>
<pre style="background-color: #f0f0f0; padding: 5px; font-family: Consolas; font-size:10pt;">

Activation des APIs
gcloud services enable compute.googleapis.com sqladmin.googleapis.com storage.googleapis.com cloudfunctions.googleapis.com cloudscheduler.googleapis.com pubsub.googleapis.com iamcredentials.googleapis.com

Réservation IP statique
gcloud compute addresses create ip-statique-jerome --region us-central1
gcloud compute instances delete-access-config jerome --access-config-name="external-nat"
gcloud compute instances add-access-config jerome --address=34.123.247.153 --access-config-name="external-nat"

Connexion SSH
ssh kouamkjj@34.123.247.153

Installation Apache/PHP
sudo apt update && sudo apt install -y apache2 php libapache2-mod-php php-mysql php-curl php-fileinfo

Installation Mailpit
sudo bash < <(curl -sL https://raw.githubusercontent.com/axllent/mailpit/develop/install.sh)

Configuration SSH
sudo nano /etc/ssh/sshd_config
sudo systemctl restart ssh

Fail2ban
sudo apt install -y fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local
sudo systemctl restart fail2ban

Création base de données (depuis la VM)
mysql -h 10.111.80.3 -u root -p
CREATE DATABASE partage_fichiers;
USE partage_fichiers;
CREATE TABLE fichiers (...);
CREATE USER 'jerome'@'10.128.0.2' IDENTIFIED BY 'Password123!';
GRANT ALL PRIVILEGES ON partage_fichiers.* TO 'jerome'@'10.128.0.2';
FLUSH PRIVILEGES;

Installation bibliothèque PHP
cd /var/www/html
composer require google/cloud-storage

Déploiement Cloud Function (depuis Cloud Shell)
mkdir purge_function && cd purge_function
nano main.py (coller le code)
nano requirements.txt
gcloud pubsub topics create purge-topic
gcloud functions deploy purge-function --runtime python39 --trigger-topic purge-topic --entry-point purge_expired_files --set-env-vars DB_USER=jerome,DB_PASS=Password123!,DB_NAME=partage_fichiers,DB_HOST=10.111.80.3,BUCKET_NAME=buckets_jerome --region us-central1
gcloud scheduler jobs create pubsub purge-job --schedule "0 * * * *" --topic purge-topic --message-body "Purge" --location us-central1
</pre>
<p style="font-size:11pt;"> </p>
<p style="font-size:11pt;">--- Fin du rapport ---</p>
</content>
</document>
