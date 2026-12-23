# Investsafe-
InvestSafe investor portfolio tracker
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>InvestSafe — Investor Portfolio</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: Arial, sans-serif; }
    body { background: #0f172a; color: #f8fafc; line-height: 1.5; padding-bottom: 48px; }
    header { display: flex; justify-content: space-between; align-items: center; padding: 14px 5%; background: #1e293b; border-bottom: 1px solid #334155; flex-wrap: wrap; gap: 10px; }
    .logo { font-size: 1.3rem; font-weight: bold; color: #22c55e; }
    .nav-right { display: flex; align-items: center; gap: 10px; }
    .badge { background: rgba(34, 197, 94, 0.15); color: #22c55e; padding: 5px 12px; border-radius: 20px; font-size: 0.85rem; font-weight: bold; }
    .btn-outline { background: transparent; color: #f8fafc; border: 1px solid #475569; padding: 6px 12px; border-radius: 6px; cursor: pointer; font-size: 0.85rem; }
    .btn-outline:hover { border-color: #22c55e; color: #22c55e; }

    /* Login / Profile Overlay */
    #loginScreen { max-width: 440px; margin: 60px auto; padding: 28px; background: #1e293b; border-radius: 12px; border: 1px solid #334155; }
    #loginScreen h2 { margin-bottom: 6px; color: #22c55e; }
    #loginScreen p { color: #94a3b8; font-size: 0.9rem; margin-bottom: 20px; }
    .field { margin-bottom: 14px; }
    .field label { display: block; font-size: 0.85rem; color: #cbd5e1; margin-bottom: 5px; }
    input, select, button { width: 100%; padding: 10px; border-radius: 6px; border: 1px solid #334155; background: #0f172a; color: #f8fafc; font-size: 0.95rem; }
    button.primary { background: #22c55e; color: #0f172a; font-weight: bold; border: none; cursor: pointer; margin-top: 6px; }
    button.primary:hover { opacity: 0.9; }

    /* Main Dashboard */
    #dashboard { display: none; max-width: 1000px; margin: 24px auto; padding: 0 16px; }
    .summary { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 16px; margin-bottom: 24px; }
    .card { background: #1e293b; padding: 20px; border-radius: 10px; border: 1px solid #334155; }
    .card h4 { color: #94a3b8; font-size: 0.8rem; margin-bottom: 6px; text-transform: uppercase; }
    .card .value { font-size: 1.6rem; font-weight: bold; }
    .green { color: #22c55e; }
    .yellow { color: #eab308; }

    .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 20px; margin-bottom: 24px; }
    .panel { background: #1e293b; padding: 20px; border-radius: 10px; border: 1px solid #334155; margin-bottom: 24px; overflow-x: auto; }
    .grid-2 .panel { margin-bottom: 0; }
    .panel h3 { margin-bottom: 14px; font-size: 1.1rem; }

    table { width: 100%; border-collapse: collapse; min-width: 480px; }
    th, td { text-align: left; padding: 12px 10px; border-bottom: 1px solid #334155; font-size: 0.95rem; }
    th { color: #94a3b8; font-size: 0.85rem; }
    .risk-low { color: #22c55e; font-weight: bold; }
    .risk-med { color: #eab308; font-weight: bold; }
    .btn-del { width: auto; background: transparent; color: #ef4444; border: 1px solid #ef4444; padding: 4px 10px; font-size: 0.8rem; cursor: pointer; border-radius: 6px; }

    .form-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 12px; }
    .chart-wrap { max-width: 280px; margin: 0 auto; }
    .calc-result { margin-top: 16px; padding: 14px; background: #0f172a; border-radius: 8px; border: 1px solid #334155; }
    .calc-result .big { font-size: 1.5rem; font-weight: bold; color: #22c55e; }
    .note { color: #94a3b8; font-size: 0.82rem; margin-top: 10px; }
    .hidden { display: none !important; }
  </style>
</head>
<body>
  <header>
    <div class="logo">InvestSafe Portfolio</div>
    <div class="nav-right hidden" id="navControls">
      <span class="badge" id="navUserBadge">Investor</span>
      <button class="btn-outline" style="width:auto;" onclick="openProfile()">Profile</button>
      <button class="btn-outline" style="width:auto;" onclick="logout()">Sign Out</button>
    </div>
  </header>

  <!-- LOGIN / INVESTOR PROFILE SCREEN -->
  <section id="loginScreen">
    <h2 id="loginTitle">Investor Sign In</h2>
    <p>Create your demo investor profile to access your portfolio, allocation chart, and return calculator.</p>
    <form id="profileForm">
      <div class="field">
        <label for="invName">Full Name</label>
        <input type="text" id="invName" placeholder="e.g. Rayman Okafor" required />
      </div>
      <div class="field">
        <label for="invEmail">Email Address</label>
        <input type="email" id="invEmail" placeholder="investor@example.com" required />
      </div>
      <div class="field">
        <label for="invGoal">Investor Risk Profile</label>
        <select id="invGoal">
          <option value="Conservative">Conservative (Low Risk)</option>
          <option value="Balanced" selected>Balanced (Medium Risk)</option>
          <option value="Growth">Growth (Higher Return)</option>
        </select>
      </div>
      <button type="submit" class="primary">Enter Portfolio Dashboard</button>
    </form>
    <p class="note">Demo mode: Profile data is stored locally in your browser. Do not enter real banking passwords.</p>
  </section>

  <!-- MAIN PORTFOLIO DASHBOARD -->
  <main id="dashboard">
    <section class="summary">
      <div class="card">
        <h4>Total Portfolio Value</h4>
        <div class="value" id="totalValue">$0</div>
      </div>
      <div class="card">
        <h4>Average Risk Score</h4>
        <div class="value green" id="riskScore">Low</div>
      </div>
      <div class="card">
        <h4>Investor Profile</h4>
        <div class="value" id="profileGoal" style="font-size:1.3rem;">Balanced</div>
      </div>
      <div class="card">
        <h4>Total Holdings</h4>
        <div class="value" id="assetCount">0</div>
      </div>
    </section>

    <div class="grid-2">
      <!-- PIE CHART -->
      <section class="panel">
        <h3>Asset Allocation</h3>
        <div class="chart-wrap">
          <canvas id="allocationChart"></canvas>
        </div>
      </section>

      <!-- RETURN CALCULATOR -->
      <section class="panel">
        <h3>Projected Return Calculator</h3>
        <div class="field">
          <label for="calcPrincipal">Starting Amount ($)</label>
          <input type="number" id="calcPrincipal" value="16500" min="0" />
        </div>
        <div class="field">
          <label for="calcMonthly">Monthly Contribution ($)</label>
          <input type="number" id="calcMonthly" value="500" min="0" />
        </div>
        <div class="form-grid">
          <div class="field">
            <label for="calcRate">Annual Return (%)</label>
            <input type="number" id="calcRate" value="8" step="0.5" min="0" />
          </div>
          <div class="field">
            <label for="calcYears">Years</label>
            <input type="number" id="calcYears" value="10" min="1" max="50" />
          </div>
        </div>
        <button class="primary" onclick="calculateReturn()">Calculate Projection</button>
        <div class="calc-result">
          <div style="font-size:0.85rem; color:#94a3b8;">Projected Future Value</div>
          <div class="big" id="calcTotal">$0</div>
          <div style="font-size:0.85rem; color:#cbd5e1; margin-top:4px;" id="calcBreakdown"></div>
        </div>
      </section>
    </div>

    <!-- HOLDINGS TABLE -->
    <section class="panel">
      <h3>Your Verified Holdings</h3>
      <table>
        <thead>
          <tr>
            <th>Asset</th>
            <th>Category</th>
            <th>Amount ($)</th>
            <th>Risk Level</th>
            <th>Action</th>
          </tr>
        </thead>
        <tbody id="portfolioBody"></tbody>
      </table>
      <p class="note">Changes update your pie chart and save automatically in your browser.</p>
    </section>

    <!-- ADD ASSET FORM -->
    <section class="panel">
      <h3>Add New Investment</h3>
      <form id="addForm" class="form-grid">
        <input type="text" id="assetName" placeholder="Asset name (e.g. Treasury Bills)" required />
        <select id="assetCat">
          <option value="Fixed Income">Fixed Income</option>
          <option value="Index Fund / ETF">Index Fund / ETF</option>
          <option value="Blue-Chip Stock">Blue-Chip Stock</option>
          <option value="Real Estate">Real Estate</option>
          <option value="Cash Reserve">Cash Reserve</option>
        </select>
        <input type="number" id="assetAmt" placeholder="Amount ($)" min="1" required />
        <select id="assetRisk">
          <option value="Low">Low Risk</option>
          <option value="Medium">Medium Risk</option>
        </select>
        <button type="submit" class="primary" style="margin-top:0;">Add to Portfolio</button>
      </form>
    </section>
  </main>

  <script>
    const defaultAssets = [
      { name: "Government Treasury Bills", category: "Fixed Income", amount: 5000, risk: "Low" },
      { name: "S&P 500 Index ETF", category: "Index Fund / ETF", amount: 8500, risk: "Medium" },
      { name: "Money Market Fund", category: "Cash Reserve", amount: 3000, risk: "Low" }
    ];

    let assets = JSON.parse(localStorage.getItem("investsafe_portfolio")) || defaultAssets;
    let profile = JSON.parse(localStorage.getItem("investsafe_profile")) || null;
    let pieChart = null;

    function showDashboard() {
      document.getElementById("loginScreen").style.display = "none";
      document.getElementById("dashboard").style.display = "block";
      document.getElementById("navControls").classList.remove("hidden");
      document.getElementById("navUserBadge").textContent = profile.name;
      document.getElementById("profileGoal").textContent = profile.goal;
      render();
      calculateReturn();
    }

    function openProfile() {
      document.getElementById("invName").value = profile.name;
      document.getElementById("invEmail").value = profile.email;
      document.getElementById("invGoal").value = profile.goal;
      document.getElementById("loginTitle").textContent = "Edit Investor Profile";
      document.getElementById("dashboard").style.display = "none";
      document.getElementById("loginScreen").style.display = "block";
    }

    function logout() {
      localStorage.removeItem("investsafe_profile");
      profile = null;
      document.getElementById("profileForm").reset();
      document.getElementById("loginTitle").textContent = "Investor Sign In";
      document.getElementById("navControls").classList.add("hidden");
      document.getElementById("dashboard").style.display = "none";
      document.getElementById("loginScreen").style.display = "block";
    }

    document.getElementById("profileForm").addEventListener("submit", (e) => {
      e.preventDefault();
      profile = {
        name: document.getElementById("invName").value.trim(),
        email: document.getElementById("invEmail").value.trim(),
        goal: document.getElementById("invGoal").value
      };
      localStorage.setItem("investsafe_profile", JSON.stringify(profile));
      showDashboard();
    });

    function renderChart() {
      const totalsByCat = {};
      assets.forEach((a) => {
        totalsByCat[a.category] = (totalsByCat[a.category] || 0) + Number(a.amount);
      });
      const labels = Object.keys(totalsByCat);
      const data = Object.values(totalsByCat);
      const colors = ["#22c55e", "#3b82f6", "#eab308", "#a855f7", "#06b6d4", "#f97316"];

      const ctx = document.getElementById("allocationChart").getContext("2d");
      if (pieChart) pieChart.destroy();
      pieChart = new Chart(ctx, {
        type: "doughnut",
        data: {
          labels: labels.length ? labels : ["No Assets"],
          datasets: [{
            data: data.length ? data : [1],
            backgroundColor: data.length ? colors.slice(0, labels.length) : ["#334155"],
            borderColor: "#1e293b",
            borderWidth: 2
          }]
        },
        options: {
          responsive: true,
          plugins: {
            legend: {
              position: "bottom",
              labels: { color: "#e2e8f0", boxWidth: 12, padding: 12 }
            }
          }
        }
      });
    }

    function render() {
      const tbody = document.getElementById("portfolioBody");
      tbody.innerHTML = "";
      let total = 0;
      let medCount = 0;

      assets.forEach((item, index) => {
        total += Number(item.amount);
        if (item.risk === "Medium") medCount++;
        const riskClass = item.risk === "Low" ? "risk-low" : "risk-med";
        tbody.innerHTML += `
          <tr>
            <td><strong>${item.name}</strong></td>
            <td>${item.category}</td>
            <td>$${Number(item.amount).toLocaleString()}</td>
            <td class="${riskClass}">${item.risk}</td>
            <td><button class="btn-del" onclick="removeAsset(${index})">Remove</button></td>
          </tr>
        `;
      });

      document.getElementById("totalValue").textContent = "$" + total.toLocaleString();
      document.getElementById("assetCount").textContent = assets.length;
      document.getElementById("calcPrincipal").value = total;

      const riskEl = document.getElementById("riskScore");
      if (assets.length === 0) {
        riskEl.textContent = "—";
        riskEl.className = "value";
      } else if (medCount > assets.length / 2) {
        riskEl.textContent = "Moderate";
        riskEl.className = "value yellow";
      } else {
        riskEl.textContent = "Low";
        riskEl.className = "value green";
      }

      localStorage.setItem("investsafe_portfolio", JSON.stringify(assets));
      renderChart();
    }

    function removeAsset(index) {
      assets.splice(index, 1);
      render();
      calculateReturn();
    }

    document.getElementById("addForm").addEventListener("submit", (e) => {
      e.preventDefault();
      assets.push({
        name: document.getElementById("assetName").value.trim(),
        category: document.getElementById("assetCat").value,
        amount: Number(document.getElementById("assetAmt").value),
        risk: document.getElementById("assetRisk").value
      });
      e.target.reset();
      render();
      calculateReturn();
    });

    function calculateReturn() {
      const p = Number(document.getElementById("calcPrincipal").value) || 0;
      const m = Number(document.getElementById("calcMonthly").value) || 0;
      const annualRate = (Number(document.getElementById("calcRate").value) || 0) / 100;
      const years = Number(document.getElementById("calcYears").value) || 0;

      const r = annualRate / 12;
      const n = years * 12;
      let fv = p;

      if (r > 0) {
        fv = p * Math.pow(1 + r, n) + m * ((Math.pow(1 + r, n) - 1) / r);
      } else {
        fv = p + m * n;
      }

      const contributed = p + m * n;
      const gain = fv - contributed;

      document.getElementById("calcTotal").textContent = "$" + Math.round(fv).toLocaleString();
      document.getElementById("calcBreakdown").textContent =
        `Total Contributed: $${Math.round(contributed).toLocaleString()} • Estimated Gain: $${Math.round(gain).toLocaleString()}`;
    }

    if (profile) {
      showDashboard();
    }
  </script>
</body>
</html>
