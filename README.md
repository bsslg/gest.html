<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>THE BOSS LOUNGE - Personnel</title>
<style>
*{box-sizing:border-box}
body{
    margin:0;
    font-family:Arial,sans-serif;
    background:#0d0d0d;
    color:#fff;
}
header{
    background:#000;
    padding:20px 15px;
    text-align:center;
    border-bottom:2px solid #d4af37;
}
header h1{
    margin:0;
    color:#d4af37;
    font-size:25px;
}
header p{
    margin:7px 0 0;
    color:#bbb;
}
.container{
    max-width:1200px;
    margin:auto;
    padding:15px;
}
.cards{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:12px;
    margin-bottom:20px;
}
.card{
    background:#191919;
    border:1px solid #333;
    border-radius:12px;
    padding:16px;
    text-align:center;
}
.card span{
    display:block;
    color:#aaa;
    font-size:13px;
}
.card strong{
    display:block;
    color:#d4af37;
    font-size:23px;
    margin-top:7px;
}
.section{
    background:#171717;
    border:1px solid #333;
    border-radius:12px;
    padding:18px;
    margin-bottom:20px;
}
.section h2{
    color:#d4af37;
    margin-top:0;
}
.grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:12px;
}
label{
    display:block;
    color:#bbb;
    font-size:13px;
    margin-bottom:5px;
}
input,select,textarea{
    width:100%;
    padding:12px;
    background:#0d0d0d;
    color:#fff;
    border:1px solid #444;
    border-radius:8px;
}
textarea{
    min-height:80px;
    resize:vertical;
}
button{
    border:0;
    border-radius:8px;
    padding:11px 14px;
    font-weight:bold;
    cursor:pointer;
}
.btn-primary{
    background:#d4af37;
    color:#000;
}
.btn-secondary{
    background:#333;
    color:#fff;
}
.btn-danger{
    background:#9d3030;
    color:#fff;
}
.btn-success{
    background:#287a43;
    color:#fff;
}
.btn-warning{
    background:#8b681f;
    color:#fff;
}
.buttons{
    display:flex;
    gap:8px;
    flex-wrap:wrap;
    margin-top:15px;
}
.search{
    display:grid;
    grid-template-columns:2fr 1fr 1fr;
    gap:10px;
    margin-bottom:15px;
}
.table-wrap{
    overflow-x:auto;
}
table{
    width:100%;
    min-width:1100px;
    border-collapse:collapse;
}
th{
    background:#d4af37;
    color:#000;
    padding:11px;
}
td{
    border-bottom:1px solid #333;
    padding:10px;
    text-align:center;
}
tr:hover{
    background:#222;
}
.badge{
    display:inline-block;
    padding:5px 8px;
    border-radius:20px;
    font-size:12px;
    font-weight:bold;
}
.present{
    background:#1d6135;
    color:#fff;
}
.absent{
    background:#8d3030;
    color:#fff;
}
.retard{
    background:#8a681e;
    color:#fff;
}
.conge{
    background:#365d8b;
    color:#fff;
}
.attente{
    background:#555;
    color:#fff;
}
.modal{
    display:none;
    position:fixed;
    inset:0;
    background:rgba(0,0,0,.75);
    z-index:10;
    padding:20px;
    overflow:auto;
}
.modal-content{
    max-width:600px;
    margin:30px auto;
    background:#181818;
    border:1px solid #d4af37;
    border-radius:14px;
    padding:20px;
}
.close{
    float:right;
    font-size:25px;
    cursor:pointer;
}
.hidden{
    display:none;
}
@media(max-width:800px){
    .cards{
        grid-template-columns:repeat(2,1fr);
    }
    .grid{
        grid-template-columns:1fr;
    }
    .search{
        grid-template-columns:1fr;
    }
}
@media(max-width:450px){
    .cards{
        grid-template-columns:1fr 1fr;
    }
    .card{
        padding:12px 7px;
    }
    .card strong{
        font-size:18px;
    }
}
</style>
</head>
<body>
<header>
    <h1>THE BOSS LOUNGE</h1>
    <p>Gestion du personnel</p>
</header>
<div class="container">
<!-- TABLEAU DE BORD -->
<div class="cards">
<div class="card">
<span>Personnel</span>
<strong id="totalPersonnel">0</strong>
</div>
<div class="card">
<span>Présents</span>
<strong id="totalPresent">0</strong>
</div>
<div class="card">
<span>Absents</span>
<strong id="totalAbsent">0</strong>
</div>
<div class="card">
<span>Salaires nets</span>
<strong id="totalSalaires">0 GNF</strong>
</div>
</div>
<!-- FORMULAIRE -->
<div class="section">
<h2 id="formTitle">➕ Ajouter un membre du personnel</h2>
<div class="grid">
<div>
<label>Nom et prénom *</label>
<input id="nom" type="text" placeholder="Ex : Mohamed Camara">
</div>
<div>
<label>Fonction *</label>
<select id="fonction">
<option value="">Sélectionner</option>
<option>Gérante</option>
<option>Caissière</option>
<option>Serveuse</option>
<option>DJ</option>
<option>Sécurité</option>
<option>Préparateur chicha</option>
<option>Nettoyage</option>
<option>Responsable</option>
<option>Autre</option>
</select>
</div>
<div>
<label>Téléphone</label>
<input id="telephone" type="tel" placeholder="62...">
</div>
<div>
<label>Date d'embauche</label>
<input id="dateEmbauche" type="date">
</div>
<div>
<label>Salaire de base</label>
<input id="salaire" type="number" min="0" placeholder="0">
</div>
<div>
<label>Avance</label>
<input id="avance" type="number" min="0" placeholder="0">
</div>
<div>
<label>Retenue</label>
<input id="retenue" type="number" min="0" placeholder="0">
</div>
<div>
<label>Statut</label>
<select id="statut">
<option>Actif</option>
<option>En congé</option>
<option>Suspendu</option>
<option>Sorti</option>
</select>
</div>
<div>
<label>Observation</label>
<input id="observation" type="text" placeholder="Observation">
</div>
</div>
<div class="buttons">
<button class="btn-primary" onclick="enregistrerPersonnel()">
💾 Enregistrer
</button>
<button class="btn-secondary" onclick="annulerModification()">
↩ Annuler
</button>
</div>
</div>
<!-- RECHERCHE -->
<div class="section">
<h2>🔎 Rechercher un employé</h2>
<div class="search">
<input id="recherche"
       type="text"
       placeholder="Nom, téléphone..."
       oninput="afficherPersonnel()">
<select id="filtreFonction" onchange="afficherPersonnel()">
<option value="">Toutes les fonctions</option>
<option>Gérante</option>
<option>Caissière</option>
<option>Serveuse</option>
<option>DJ</option>
<option>Sécurité</option>
<option>Préparateur chicha</option>
<option>Nettoyage</option>
<option>Responsable</option>
<option>Autre</option>
</select>
<select id="filtreStatut" onchange="afficherPersonnel()">
<option value="">Tous les statuts</option>
<option>Actif</option>
<option>En congé</option>
<option>Suspendu</option>
<option>Sorti</option>
</select>
</div>
</div>
<!-- LISTE -->
<div class="section">
<h2>👥 Personnel</h2>
<div class="table-wrap">
<table>
<thead>
<tr>
<th>#</th>
<th>Nom</th>
<th>Fonction</th>
<th>Téléphone</th>
<th>Embauche</th>
<th>Salaire</th>
<th>Avance</th>
<th>Retenue</th>
<th>Net</th>
<th>Statut</th>
<th>Présence</th>
<th>Actions</th>
</tr>
</thead>
<tbody id="personnelTable"></tbody>
</table>
</div>
</div>
<!-- PRÉSENCE -->
<div class="section">
<h2>📅 Présence du jour</h2>
<p id="datePresence"></p>
<div class="table-wrap">
<table>
<thead>
<tr>
<th>#</th>
<th>Nom</th>
<th>Fonction</th>
<th>Présence</th>
<th>Retard</th>
</tr>
</thead>
<tbody id="presenceTable"></tbody>
</table>
</div>
</div>
<!-- ACTIONS -->
<div class="section">
<h2>⚙️ Gestion des données</h2>
<div class="buttons">
<button class="btn-success" onclick="exporterCSV()">
📥 Exporter CSV
</button>
<button class="btn-secondary" onclick="window.print()">
🖨️ Imprimer
</button>
<button class="btn-danger" onclick="supprimerTout()">
🗑️ Supprimer toutes les données
</button>
</div>
</div>
</div>
<!-- MODAL FICHE -->
<div class="modal" id="modal">
<div class="modal-content">
<span class="close" onclick="fermerModal()">×</span>
<h2>👤 Fiche du personnel</h2>
<div id="fiche"></div>
</div>
</div>
<script>
let personnel =
JSON.parse(localStorage.getItem("bossPersonnel")) || [];
let modificationIndex = -1;
const aujourdHui =
new Date().toISOString().split("T")[0];
document.getElementById("datePresence").textContent =
"Date : " + aujourdHui;
/* SAUVEGARDE */
function sauvegarder(){
localStorage.setItem(
"bossPersonnel",
JSON.stringify(personnel)
);
}
/* AJOUT / MODIFICATION */
function enregistrerPersonnel(){
const nom =
document.getElementById("nom").value.trim();
const fonction =
document.getElementById("fonction").value;
const telephone =
document.getElementById("telephone").value.trim();
const dateEmbauche =
document.getElementById("dateEmbauche").value;
const salaire =
Number(document.getElementById("salaire").value) || 0;
const avance =
Number(document.getElementById("avance").value) || 0;
const retenue =
Number(document.getElementById("retenue").value) || 0;
const statut =
document.getElementById("statut").value;
const observation =
document.getElementById("observation").value.trim();
if(!nom || !fonction){
alert("Veuillez remplir le nom et la fonction.");
return;
}
const employe = {
nom,
fonction,
telephone,
dateEmbauche,
salaire,
avance,
retenue,
statut,
observation,
presence:
modificationIndex >= 0
? personnel[modificationIndex].presence
: "En attente",
retard:
modificationIndex >= 0
? personnel[modificationIndex].retard
: false,
historiquePaiements:
modificationIndex >= 0
? personnel[modificationIndex].historiquePaiements || []
: []
};
if(modificationIndex >= 0){
personnel[modificationIndex] = employe;
alert("Personnel modifié avec succès.");
}else{
personnel.push(employe);
alert("Personnel ajouté avec succès.");
}
sauvegarder();
viderFormulaire();
afficherPersonnel();
}
/* AFFICHAGE */
function afficherPersonnel(){
const recherche =
document.getElementById("recherche").value.toLowerCase();
const filtreFonction =
document.getElementById("filtreFonction").value;
const filtreStatut =
document.getElementById("filtreStatut").value;
const tbody =
document.getElementById("personnelTable");
tbody.innerHTML = "";
personnel
.filter(p => {
const texte =
(p.nom + " " + p.telephone)
.toLowerCase();
return (
texte.includes(recherche) &&
(!filtreFonction || p.fonction === filtreFonction) &&
(!filtreStatut || p.statut === filtreStatut)
);
})
.forEach((p,index)=>{
const vraiIndex =
personnel.indexOf(p);
const net =
Math.max(0,p.salaire-p.avance-p.retenue);
let badge = "attente";
if(p.presence==="Présent")
badge="present";
if(p.presence==="Absent")
badge="absent";
if(p.presence==="Retard")
badge="retard";
if(p.presence==="Congé")
badge="conge";
tbody.innerHTML += `
<tr>
<td>${vraiIndex+1}</td>
<td>${p.nom}</td>
<td>${p.fonction}</td>
<td>${p.telephone || "-"}</td>
<td>${p.dateEmbauche || "-"}</td>
<td>${format(p.salaire)}</td>
<td>${format(p.avance)}</td>
<td>${format(p.retenue)}</td>
<td><strong>${format(net)}</strong></td>
<td>${p.statut}</td>
<td>
<span class="badge ${badge}">
${p.presence}
</span>
</td>
<td>
<button class="btn-secondary"
onclick="voirFiche(${vraiIndex})">
👁️
</button>
<button class="btn-warning"
onclick="modifier(${vraiIndex})">
✏️
</button>
<button class="btn-danger"
onclick="supprimer(${vraiIndex})">
🗑️
</button>
</td>
</tr>
`;
});
afficherPresence();
actualiserDashboard();
}
/* PRESENCE */
function afficherPresence(){
const tbody =
document.getElementById("presenceTable");
tbody.innerHTML="";
personnel.forEach((p,index)=>{
if(p.statut==="Sorti")
return;
let badge="attente";
if(p.presence==="Présent")
badge="present";
if(p.presence==="Absent")
badge="absent";
if(p.presence==="Retard")
badge="retard";
if(p.presence==="Congé")
badge="conge";
tbody.innerHTML += `
<tr>
<td>${index+1}</td>
<td>${p.nom}</td>
<td>${p.fonction}</td>
<td>
<button class="btn-success"
onclick="presence(${index},'Présent')">
Présent
</button>
<button class="btn-danger"
onclick="presence(${index},'Absent')">
Absent
</button>
<button class="btn-warning"
onclick="presence(${index},'Retard')">
Retard
</button>
<button class="btn-secondary"
onclick="presence(${index},'Congé')">
Congé
</button>
<br><br>
<span class="badge ${badge}">
${p.presence}
</span>
</td>
<td>
<button class="btn-warning"
onclick="marquerRetard(${index})">
${p.retard ? "Retard ✓" : "Marquer retard"}
</button>
</td>
</tr>
`;
});
}
/* CHANGER PRESENCE */
function presence(index,statut){
personnel[index].presence=statut;
sauvegarder();
afficherPersonnel();
}
/* RETARD */
function marquerRetard(index){
personnel[index].retard =
!personnel[index].retard;
if(personnel[index].retard)
personnel[index].presence="Retard";
sauvegarder();
afficherPersonnel();
}
/* MODIFIER */
function modifier(index){
const p=personnel[index];
document.getElementById("nom").value=p.nom;
document.getElementById("fonction").value=p.fonction;
document.getElementById("telephone").value=p.telephone;
document.getElementById("dateEmbauche").value=p.dateEmbauche;
document.getElementById("salaire").value=p.salaire;
document.getElementById("avance").value=p.avance;
document.getElementById("retenue").value=p.retenue;
document.getElementById("statut").value=p.statut;
document.getElementById("observation").value=p.observation;
modificationIndex=index;
document.getElementById("formTitle").textContent =
"✏️ Modifier le personnel";
window.scrollTo({
top:0,
behavior:"smooth"
});
}
/* ANNULER */
function annulerModification(){
modificationIndex=-1;
viderFormulaire();
}
/* VIDER */
function viderFormulaire(){
document.getElementById("nom").value="";
document.getElementById("fonction").value="";
document.getElementById("telephone").value="";
document.getElementById("dateEmbauche").value="";
document.getElementById("salaire").value="";
document.getElementById("avance").value="";
document.getElementById("retenue").value="";
document.getElementById("statut").value="Actif";
document.getElementById("observation").value="";
document.getElementById("formTitle").textContent =
"➕ Ajouter un membre du personnel";
modificationIndex=-1;
}
/* FICHE */
function voirFiche(index){
const p=personnel[index];
const net =
Math.max(0,p.salaire-p.avance-p.retenue);
let historique="";
if(p.historiquePaiements &&
p.historiquePaiements.length){
historique =
p.historiquePaiements
.map(x =>
`<li>${x.date} — ${format(x.montant)} GNF</li>`
)
.join("");
}else{
historique="<li>Aucun paiement enregistré</li>";
}
document.getElementById("fiche").innerHTML=`
<p><strong>Nom :</strong> ${p.nom}</p>
<p><strong>Fonction :</strong> ${p.fonction}</p>
<p><strong>Téléphone :</strong> ${p.telephone || "-"}</p>
<p><strong>Date d'embauche :</strong> ${p.dateEmbauche || "-"}</p>
<p><strong>Statut :</strong> ${p.statut}</p>
<p><strong>Présence :</strong> ${p.presence}</p>
<p><strong>Salaire de base :</strong> ${format(p.salaire)} GNF</p>
<p><strong>Avance :</strong> ${format(p.avance)} GNF</p>
<p><strong>Retenue :</strong> ${format(p.retenue)} GNF</p>
<p><strong>Net à payer :</strong> ${format(net)} GNF</p>
<p><strong>Observation :</strong> ${p.observation || "-"}</p>
<hr>
<h3>Historique des paiements</h3>
<ul>${historique}</ul>
<button class="btn-primary"
onclick="enregistrerPaiement(${index})">
💰 Enregistrer un paiement
</button>
`;
document.getElementById("modal").style.display="block";
}
/* PAIEMENT */
function enregistrerPaiement(index){
const montant =
Number(prompt("Montant payé en GNF :"));
if(!montant || montant<=0)
return;
if(!personnel[index].historiquePaiements)
personnel[index].historiquePaiements=[];
personnel[index].historiquePaiements.push({
date:new Date().toLocaleDateString("fr-FR"),
montant:montant
});
sauvegarder();
voirFiche(index);
actualiserDashboard();
}
/* FERMER MODAL */
function fermerModal(){
document.getElementById("modal").style.display="none";
}
/* SUPPRIMER */
function supprimer(index){
if(confirm("Supprimer définitivement cet employé ?")){
personnel.splice(index,1);
sauvegarder();
afficherPersonnel();
}
}
/* SUPPRIMER TOUT */
function supprimerTout(){
if(!personnel.length)
return;
if(confirm(
"ATTENTION : toutes les données du personnel seront supprimées. Continuer ?"
)){
localStorage.removeItem("bossPersonnel");
personnel=[];
afficherPersonnel();
}
}
/* DASHBOARD */
function actualiserDashboard(){
document.getElementById("totalPersonnel").textContent =
personnel.length;
document.getElementById("totalPresent").textContent =
personnel.filter(p=>p.presence==="Présent").length;
document.getElementById("totalAbsent").textContent =
personnel.filter(p=>p.presence==="Absent").length;
const total=personnel.reduce(
(sum,p)=>
sum+Math.max(0,p.salaire-p.avance-p.retenue),
0
);
document.getElementById("totalSalaires").textContent =
format(total)+" GNF";
}
/* FORMAT */
function format(nombre){
return Number(nombre||0).toLocaleString("fr-FR");
}
/* EXPORT CSV */
function exporterCSV(){
if(!personnel.length){
alert("Aucune donnée à exporter.");
return;
}
let csv =
"Nom;Fonction;Téléphone;Date embauche;Salaire;Avance;Retenue;Net;Statut;Présence;Retard;Observation\n";
personnel.forEach(p=>{
const net =
Math.max(0,p.salaire-p.avance-p.retenue);
csv += [
p.nom,
p.fonction,
p.telephone,
p.dateEmbauche,
p.salaire,
p.avance,
p.retenue,
net,
p.statut,
p.presence,
p.retard ? "Oui":"Non",
p.observation
].join(";")+"\n";
});
const blob =
new Blob(["\ufeff"+csv],{
type:"text/csv;charset=utf-8;"
});
const url =
URL.createObjectURL(blob);
const a=document.createElement("a");
a.href=url;
a.download=
"THE_BOSS_LOUNGE_PERSONNEL.csv";
a.click();
URL.revokeObjectURL(url);
}
/* INITIALISATION */
afficherPersonnel();
</script>
</body>
</html>
