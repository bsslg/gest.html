<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>THE BOSS LOUNGE - Personnel</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #111;
    color: #fff;
}

header {
    background: linear-gradient(135deg, #000, #1c1c1c);
    padding: 22px 15px;
    text-align: center;
    border-bottom: 2px solid #d4af37;
}

header h1 {
    margin: 0;
    color: #d4af37;
    font-size: 25px;
}

header p {
    margin: 6px 0 0;
    color: #ddd;
}

.container {
    max-width: 1100px;
    margin: auto;
    padding: 15px;
}

.dashboard {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 12px;
    margin-bottom: 20px;
}

.card {
    background: #1c1c1c;
    border: 1px solid #333;
    border-radius: 12px;
    padding: 18px;
    text-align: center;
}

.card h3 {
    margin: 0;
    color: #bbb;
    font-size: 14px;
}

.card strong {
    display: block;
    margin-top: 8px;
    color: #d4af37;
    font-size: 25px;
}

.section {
    background: #181818;
    padding: 18px;
    border-radius: 12px;
    margin-bottom: 20px;
    border: 1px solid #333;
}

.section h2 {
    color: #d4af37;
    margin-top: 0;
}

.form-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
}

input, select {
    width: 100%;
    padding: 12px;
    border-radius: 8px;
    border: 1px solid #555;
    background: #111;
    color: white;
}

button {
    border: none;
    padding: 11px 15px;
    border-radius: 8px;
    cursor: pointer;
    font-weight: bold;
}

.btn-add {
    background: #d4af37;
    color: #000;
    margin-top: 15px;
    width: 100%;
}

.btn-delete {
    background: #a83232;
    color: white;
}

.btn-presence {
    background: #287a43;
    color: white;
}

.btn-absence {
    background: #8a651f;
    color: white;
}

.table-container {
    overflow-x: auto;
}

table {
    width: 100%;
    border-collapse: collapse;
    min-width: 900px;
}

th {
    background: #d4af37;
    color: #000;
    padding: 12px;
}

td {
    padding: 10px;
    border-bottom: 1px solid #333;
    text-align: center;
}

tr:hover {
    background: #222;
}

.status-present {
    color: #45d477;
    font-weight: bold;
}

.status-absent {
    color: #ff6969;
    font-weight: bold;
}

.status-attente {
    color: #d4af37;
    font-weight: bold;
}

.actions {
    display: flex;
    gap: 5px;
    justify-content: center;
}

@media (max-width: 700px) {
    .dashboard {
        grid-template-columns: repeat(2, 1fr);
    }

    .form-grid {
        grid-template-columns: 1fr;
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
    <div class="dashboard">

        <div class="card">
            <h3>Personnel total</h3>
            <strong id="totalPersonnel">0</strong>
        </div>

        <div class="card">
            <h3>Présents</h3>
            <strong id="totalPresent">0</strong>
        </div>

        <div class="card">
            <h3>Absents</h3>
            <strong id="totalAbsent">0</strong>
        </div>

        <div class="card">
            <h3>Salaires à payer</h3>
            <strong id="totalSalaires">0</strong>
        </div>

    </div>

    <!-- AJOUT PERSONNEL -->
    <div class="section">

        <h2>➕ Ajouter un membre du personnel</h2>

        <div class="form-grid">

            <input type="text" id="nom" placeholder="Nom et prénom">

            <select id="fonction">
                <option value="">Choisir la fonction</option>
                <option>Gérante</option>
                <option>Caissière</option>
                <option>Serveuse</option>
                <option>DJ</option>
                <option>Sécurité</option>
                <option>Préparateur chicha</option>
                <option>Nettoyage</option>
                <option>Autre</option>
            </select>

            <input type="tel" id="telephone" placeholder="Téléphone">

            <input type="date" id="dateEmbauche">

            <input type="number" id="salaire" placeholder="Salaire mensuel">

            <input type="number" id="avance" placeholder="Avance reçue">

        </div>

        <button class="btn-add" onclick="ajouterPersonnel()">
            AJOUTER LE PERSONNEL
        </button>

    </div>

    <!-- LISTE DU PERSONNEL -->
    <div class="section">

        <h2>👥 Liste du personnel</h2>

        <div class="table-container">

            <table>

                <thead>
                    <tr>
                        <th>#</th>
                        <th>Nom</th>
                        <th>Fonction</th>
                        <th>Téléphone</th>
                        <th>Date embauche</th>
                        <th>Salaire</th>
                        <th>Avance</th>
                        <th>Net à payer</th>
                        <th>Présence</th>
                        <th>Actions</th>
                    </tr>
                </thead>

                <tbody id="personnelTable"></tbody>

            </table>

        </div>

    </div>

</div>

<script>

let personnel = JSON.parse(localStorage.getItem("bossPersonnel")) || [];

function sauvegarder() {
    localStorage.setItem("bossPersonnel", JSON.stringify(personnel));
}

function ajouterPersonnel() {

    const nom = document.getElementById("nom").value.trim();
    const fonction = document.getElementById("fonction").value;
    const telephone = document.getElementById("telephone").value.trim();
    const dateEmbauche = document.getElementById("dateEmbauche").value;
    const salaire = Number(document.getElementById("salaire").value) || 0;
    const avance = Number(document.getElementById("avance").value) || 0;

    if (!nom || !fonction) {
        alert("Veuillez saisir le nom et la fonction.");
        return;
    }

    personnel.push({
        nom,
        fonction,
        telephone,
        dateEmbauche,
        salaire,
        avance,
        presence: "En attente"
    });

    sauvegarder();

    document.getElementById("nom").value = "";
    document.getElementById("fonction").value = "";
    document.getElementById("telephone").value = "";
    document.getElementById("dateEmbauche").value = "";
    document.getElementById("salaire").value = "";
    document.getElementById("avance").value = "";

    afficherPersonnel();
}

function afficherPersonnel() {

    const tbody = document.getElementById("personnelTable");

    tbody.innerHTML = "";

    personnel.forEach((p, index) => {

        const net = p.salaire - p.avance;

        let statusClass = "";

        if (p.presence === "Présent") {
            statusClass = "status-present";
        } else if (p.presence === "Absent") {
            statusClass = "status-absent";
        } else {
            statusClass = "status-attente";
        }

        tbody.innerHTML += `
            <tr>

                <td>${index + 1}</td>

                <td>${p.nom}</td>

                <td>${p.fonction}</td>

                <td>${p.telephone || "-"}</td>

                <td>${p.dateEmbauche || "-"}</td>

                <td>${p.salaire.toLocaleString()} GNF</td>

                <td>${p.avance.toLocaleString()} GNF</td>

                <td>
                    <strong>
                        ${net.toLocaleString()} GNF
                    </strong>
                </td>

                <td class="${statusClass}">
                    ${p.presence}
                </td>

                <td>

                    <div class="actions">

                        <button
                            class="btn-presence"
                            onclick="changerPresence(${index}, 'Présent')">
                            Présent
                        </button>

                        <button
                            class="btn-absence"
                            onclick="changerPresence(${index}, 'Absent')">
                            Absent
                        </button>

                        <button
                            class="btn-delete"
                            onclick="supprimerPersonnel(${index})">
                            Supprimer
                        </button>

                    </div>

                </td>

            </tr>
        `;
    });

    actualiserDashboard();
}

function changerPresence(index, statut) {

    personnel[index].presence = statut;

    sauvegarder();

    afficherPersonnel();
}

function supprimerPersonnel(index) {

    if (confirm("Voulez-vous vraiment supprimer cette personne ?")) {

        personnel.splice(index, 1);

        sauvegarder();

        afficherPersonnel();
    }
}

function actualiserDashboard() {

    document.getElementById("totalPersonnel").textContent =
        personnel.length;

    document.getElementById("totalPresent").textContent =
        personnel.filter(p => p.presence === "Présent").length;

    document.getElementById("totalAbsent").textContent =
        personnel.filter(p => p.presence === "Absent").length;

    const totalSalaires = personnel.reduce(
        (total, p) => total + (p.salaire - p.avance),
        0
    );

    document.getElementById("totalSalaires").textContent =
        totalSalaires.toLocaleString() + " GNF";
}

afficherPersonnel();

</script>

</body>
</html>
