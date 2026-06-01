# dev-13
Rapport – LAB 13 : Localisation avec OpenStreetMap (OSM)
Objectif
Créer une application Android qui :

Affiche une carte OpenStreetMap (alternative gratuite à Google Maps)

Récupère la position GPS de l’utilisateur

Envoie les coordonnées à un serveur PHP/MySQL

Affiche les positions stockées sur la carte

Bibliothèque utilisée : OSMDroid (OpenStreetMap for Android)

Prérequis
Outil	Rôle
Android Studio	Développement
XAMPP/WAMP	Serveur local (PHP + MySQL)
Appareil/émulateur	Test (GPS activé)
Connaissances	Java, Android, bases PHP/MySQL
Étape 1 – Configuration du projet
1.1 – Dépendances (build.gradle module)
gradle
implementation 'org.osmdroid:osmdroid-android:6.1.17'
implementation 'com.android.volley:volley:1.2.1'
1.2 – Permissions (AndroidManifest.xml)
xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
Étape 2 – Interface Utilisateur
activity_main.xml (écran principal) :

xml
<LinearLayout>
    <Button android:id="@+id/btnEnvoyer" android:text="Envoyer ma position" />
    <Button android:id="@+id/btnVoirCarte" android:text="Voir toutes les positions" />
</LinearLayout>
activity_carte.xml :

xml
<org.osmdroid.views.MapView
    android:id="@+id/mapView"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
Étape 3 – Activité Principale (envoi position)
java
public class MainActivity extends AppCompatActivity {
    private FusedLocationProviderClient fusedLocationClient;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        fusedLocationClient = LocationServices.getFusedLocationProviderClient(this);

        findViewById(R.id.btnEnvoyer).setOnClickListener(v -> envoyerPosition());
        findViewById(R.id.btnVoirCarte).setOnClickListener(v -> startActivity(new Intent(this, CarteActivity.class)));
    }

    private void envoyerPosition() {
        if (checkSelfPermission(Manifest.permission.ACCESS_FINE_LOCATION) == PackageManager.PERMISSION_GRANTED) {
            fusedLocationClient.getLastLocation().addOnSuccessListener(location -> {
                if (location != null) {
                    double lat = location.getLatitude();
                    double lng = location.getLongitude();
                    envoyerAuServeur(lat, lng);
                }
            });
        } else {
            requestPermissions(new String[]{Manifest.permission.ACCESS_FINE_LOCATION}, 100);
        }
    }

    private void envoyerAuServeur(double lat, double lng) {
        String url = "http://192.168.1.x/save_position.php";
        StringRequest request = new StringRequest(Request.Method.POST, url,
            response -> Toast.makeText(this, "Position envoyée", Toast.LENGTH_SHORT).show(),
            error -> Toast.makeText(this, "Erreur", Toast.LENGTH_SHORT).show()
        ) {
            @Override
            protected Map<String, String> getParams() {
                Map<String, String> params = new HashMap<>();
                params.put("latitude", String.valueOf(lat));
                params.put("longitude", String.valueOf(lng));
                return params;
            }
        };
        Volley.newRequestQueue(this).add(request);
    }
}
Étape 4 – Activité de la Carte (OSMDroid)
java
public class CarteActivity extends AppCompatActivity {
    private MapView mapView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_carte);

        mapView = findViewById(R.id.mapView);
        mapView.setTileSource(TileSourceFactory.MAPNIK);
        mapView.setMultiTouchControls(true);

        chargerPositions();
    }

    private void chargerPositions() {
        String url = "http://192.168.1.x/get_positions.php";
        JsonArrayRequest request = new JsonArrayRequest(Request.Method.GET, url, null,
            response -> {
                for (int i = 0; i < response.length(); i++) {
                    try {
                        JSONObject obj = response.getJSONObject(i);
                        double lat = obj.getDouble("latitude");
                        double lng = obj.getDouble("longitude");

                        GeoPoint point = new GeoPoint(lat, lng);
                        Marker marker = new Marker(mapView);
                        marker.setPosition(point);
                        marker.setTitle("Position");
                        mapView.getOverlays().add(marker);
                    } catch (JSONException e) { e.printStackTrace(); }
                }
                if (response.length() > 0) {
                    GeoPoint first = new GeoPoint(response.getJSONObject(0).getDouble("latitude"),
                                                   response.getJSONObject(0).getDouble("longitude"));
                    mapView.getController().setZoom(15.0);
                    mapView.getController().setCenter(first);
                }
            },
            error -> Toast.makeText(this, "Erreur chargement", Toast.LENGTH_SHORT).show()
        );
        Volley.newRequestQueue(this).add(request);
    }

    @Override
    protected void onResume() {
        super.onResume();
        mapView.onResume();
    }

    @Override
    protected void onPause() {
        super.onPause();
        mapView.onPause();
    }
}
Étape 5 – Backend (PHP/MySQL)
Base MySQL
sql
CREATE DATABASE osm_localisation;
USE osm_localisation;

CREATE TABLE positions (
    id INT PRIMARY KEY AUTO_INCREMENT,
    latitude DECIMAL(10,8),
    longitude DECIMAL(11,8),
    date_heure DATETIME DEFAULT CURRENT_TIMESTAMP
);
save_position.php
php
<?php
$conn = new mysqli("localhost", "root", "", "osm_localisation");
$lat = $_POST['latitude'];
$lng = $_POST['longitude'];
$stmt = $conn->prepare("INSERT INTO positions (latitude, longitude) VALUES (?, ?)");
$stmt->bind_param("dd", $lat, $lng);
$stmt->execute();
echo json_encode(["success" => true]);
?>
get_positions.php
php
<?php
$conn = new mysqli("localhost", "root", "", "osm_localisation");
$result = $conn->query("SELECT latitude, longitude FROM positions");
$data = [];
while ($row = $result->fetch_assoc()) {
    $data[] = $row;
}
echo json_encode($data);
?>
Étape 6 – Tester l’application
Démarrer XAMPP (Apache + MySQL)

Lancer l’app sur smartphone/émulateur (même Wi-Fi que PC)

Cliquer « Envoyer ma position » → envoi OK

Cliquer « Voir toutes les positions » → carte OSM avec markers

Bonnes pratiques & optimisations
Astuce	Pourquoi
Utiliser onResume/onPause pour MapView	Économie batterie
Demander permissions au runtime	Obligatoire API 23+
Vérifier location != null	GPS pas toujours prêt
Utiliser minDistance=0 pour tests	Mise à jour fréquente
Conclusion
Acquis	✅
OpenStreetMap avec OSMDroid	✅
GPS + Volley + PHP/MySQL	✅
Affichage markers sur OSM	✅
Architecture complète sans Google	✅
Avantage d’OSM : gratuit, sans clé API, sans quota.
