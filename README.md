<h1 align="center"> Operational Control Web </h1>

<p align="center">
  An academic web application developed to simulate <strong>logistics operations planning</strong> using graph theory. It allows users to select origin, destination, driver, vehicle, cargo, and road conditions to compute optimal transport routes with <strong>Dijkstra's Algorithm</strong> while enforcing safety and compliance validations.
</p>

<p align="center">
  <a href="README.pt-BR.md">🇧🇷 Read in Portuguese</a>
</p>

> ⚠️ **Note:** This project was developed for academic and demonstration purposes. All data used (drivers, vehicles, cargo, tolls, and traffic conditions) is **simulated** and does not represent real-world logistics operations.

---

## Features

- Interactive map and graph visualization
- Origin and destination selection
- Driver and vehicle selection
- Route calculation using **Dijkstra's Algorithm**:
  - Shortest time
  - Lowest cost
- Package/cargo selection and mandatory stop registration
- Automatic calculation of cargo weight and volume
- Driver's license (CNH) validity and category verification
- Vehicle RNTRC and hazardous materials license (MOPP) validation
- Overload and excess cubage checks
- Simulation of road conditions (rain, storm, accident, and road closure)
- Toll cost calculation
- Operational report and auditing system
- Blocking scenario for compliance irregularities
- Responsive layout for desktop and tablet

---

## Technologies Used

- **HTML5:** Application structure, forms, buttons, lists, map container, and dialogs.
- **CSS3:** Interface styling, colors, spacing, panels, buttons, and responsive layout.
- **JavaScript (ES6+):** Core logic, driver/vehicle validation, route calculation, DOM manipulation, reporting, and auditing.
- **Leaflet:** JavaScript library used to render the interactive map, markers, edges, layers, tolls, and calculated route.
- **OpenStreetMap:** Base geographic map layer source.
- **Dijkstra's Algorithm:** Computes the optimal route between cities based on shortest time or lowest cost.
- **XAMPP or Live Server:** Used to run the project locally during testing.
- **GitHub:** Source code hosting and version control.

---

## 📁 Project Structure

```text
ControleOperacionalWeb/
├── index.html
├── styles.css
├── data.js
├── app.js
├── config.example.js
├── README.md
├── README.pt-BR.md
├── MANUAL.md
└── imagens/
```

---

## Screenshots

### Main Screen
![Main screen](./imagens/TelaInicial.png)

### Test with Route and Cargo
![Perfect test](./imagens/TestePerfeito.png)

### Blocking Scenario
![Blocked test](./imagens/TesteBloqueado.png)

### Map Without Layers
![Map without cargo layers](./imagens/SemCamadasMapa.png)

### Operational Report
![System report](./imagens/RelatorioSistema.png)

---

## How to Run Locally

### 1. Clone the repository or download the files
```bash
git clone [https://github.com/CarolineGrizante/Controle-Operacional-Teoria-dos-Grafos-.git](https://github.com/CarolineGrizante/Controle-Operacional-Teoria-dos-Grafos-.git)
```

### 2. Navigate to the project folder
```bash
cd Controle-Operacional-Teoria-dos-Grafos-
```

### 3. Run the application
You can run the application using:
- **XAMPP**
- **Live Server** extension in Visual Studio Code

If using **Live Server**, open `index.html` and select **Open with Live Server**.

---

## How the Graph Works

The main map represents the logistics network as a graph:
- Each city or distribution center is a **node**
- Each highway is an **edge**
- Distance, speed, toll cost, and road condition are **edge attributes**
- A city can be accessed via multiple highways
- Dijkstra's algorithm compares all available paths
- The final route is visually highlighted on the graph

---

## Cargo and Shipments

Shipments are filtered based on the selected origin and destination.
When the hazardous cargo option is unchecked, only standard shipments are considered. When enabled, hazardous cargo can also be included, provided the driver holds a valid **MOPP** license.

The system automatically calculates:
- Total cargo weight
- Total cargo volume
- Vehicle capacity utilization percentage
- Weight overload
- Excess cubage
- MOPP requirement

---

## Traffic and Road Conditions

The project includes simulated road conditions to demonstrate their impact on route calculation:
- Normal
- Rain
- Storm
- Accident
- Road Closure (*Interdição*)

These conditions alter estimated travel time or block specific connections. Traffic is simulated; by default, the application does not query real-time traffic APIs.

---

## Optional Real Map Layer

The primary mode uses a stylized operational graph similar to the WPF prototype, which does not depend on an external map service to function.

An optional real geographic layer can be toggled to display a reference map beneath the graph. It does not replace:
- Nodes
- Edges
- Highway names
- Tolls
- The calculated route
- Logistics validation rules

If the external map provider is unavailable, the operational graph continues to work seamlessly.

---

## Notes

This system was developed for academic and demonstration purposes. All data regarding drivers, vehicles, cargo, road conditions, tolls, and traffic is **simulated**. Map visualization relies on **OpenStreetMap** data and **Leaflet**.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
