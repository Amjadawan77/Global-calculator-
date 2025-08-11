# Global-calculator-
Global calculator currency converter gold rate
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Global Tools — Currency, Gold & Loan Calculator</title>

  <!-- Tailwind CDN for quick mobile-friendly styling -->
  <script src="https://cdn.tailwindcss.com"></script>

  <style>
    /* small cosmetic tweaks */
    body { background: #f7fafc; }
    .card { background: white; box-shadow: 0 6px 18px rgba(0,0,0,.06); border-radius: 12px; }
  </style>
</head>
<body class="min-h-screen flex items-start justify-center p-4">

  <div class="w-full max-w-3xl space-y-4">

    <header class="flex items-center justify-between">
      <h1 class="text-2xl font-bold">Global Tools</h1>
      <small class="text-sm text-gray-600">Currency • Gold • Loan (EMI)</small>
    </header>

    <!-- Ad placeholder (header) -->
    <div class="card p-3 text-center text-gray-500">
      <!-- AdSense Placeholder: paste your AdSense code here when ready -->
      <div class="py-4">[Header Ad Placeholder — paste AdSense code here]</div>
    </div>

    <!-- Currency Converter -->
    <section class="card p-4">
      <h2 class="font-semibold mb-2">Currency Converter</h2>
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
        <input id="cur-amount" type="number" value="1" min="0" class="p-2 border rounded" />
        <select id="cur-from" class="p-2 border rounded"></select>
        <select id="cur-to" class="p-2 border rounded"></select>
      </div>
      <div class="mt-3 flex gap-2">
        <button id="cur-convert" class="px-4 py-2 bg-blue-600 text-white rounded">Convert</button>
        <button id="cur-swap" class="px-3 py-2 bg-gray-200 rounded">Swap</button>
        <button id="cur-refresh" class="px-3 py-2 bg-gray-200 rounded">Refresh Rates</button>
      </div>
      <p id="cur-result" class="mt-3 text-lg font-medium"></p>
    </section>

    <!-- Gold Prices -->
    <section class="card p-4">
      <h2 class="font-semibold mb-2">Gold Price (XAU) — Live</h2>
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
        <select id="gold-currency" class="p-2 border rounded"></select>
        <select id="gold-unit" class="p-2 border rounded">
          <option value="1">1 Ounce</option>
          <option value="0.1">1 Tola ≈ 0.1 oz</option>
          <option value="0.0321507466">1 Gram (oz equivalent)</option>
        </select>
        <button id="gold-get" class="px-4 py-2 bg-yellow-600 text-white rounded">Get Gold Price</button>
      </div>
      <p id="gold-result" class="mt-3 text-lg font-medium"></p>
    </section>

    <!-- Loan / EMI Calculator -->
    <section class="card p-4">
      <h2 class="font-semibold mb-2">Loan / EMI Calculator</h2>
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
        <input id="loan-amount" type="number" placeholder="Loan principal (e.g. 10000)" class="p-2 border rounded" />
        <input id="loan-rate" type="number" placeholder="Annual interest (%) e.g. 12" step="0.01" class="p-2 border rounded" />
        <input id="loan-tenure" type="number" placeholder="Tenure (months) e.g. 12" class="p-2 border rounded" />
        <select id="loan-currency" class="p-2 border rounded"></select>
      </div>
      <div class="mt-3">
        <button id="loan-calc" class="px-4 py-2 bg-green-600 text-white rounded">Calculate EMI</button>
      </div>

      <div id="loan-result" class="mt-3 text-gray-700"></div>
    </section>

    <!-- Ad placeholder (footer) -->
    <div class="card p-3 text-center text-gray-500">
      <div class="py-4">[Footer Ad Placeholder — paste AdSense code here]</div>
    </div>

    <footer class="text-xs text-gray-500 text-center">
      Powered by exchangerate.host (free, no API key). See docs for more options.
    </footer>

  </div>

  <script>
    // --- Configuration & helpers ---
    const API_BASE = 'https://api.exchangerate.host';

    // Cache symbols in localStorage for speed (refresh manually)
    async function fetchSymbols(force=false){
      const cached = localStorage.getItem('symbols_v1');
      if(cached && !force){
        return JSON.parse(cached);
      }
      const res = await fetch(API_BASE + '/symbols');
      const j = await res.json();
      if(j && j.symbols){
        localStorage.setItem('symbols_v1', JSON.stringify(j.symbols));
        return j.symbols;
      }
      throw new Error('Could not load symbols');
    }

    // populate selects
    async function populateCurrencySelectors(force=false){
      const symbols = await fetchSymbols(force);
      const keys = Object.keys(symbols).sort();
      const selects = ['cur-from','cur-to','gold-currency','loan-currency'];
      selects.forEach(id=>{
        const el = document.getElementById(id);
        if(!el) return;
        el.innerHTML = '';
        keys.forEach(code=>{
          const opt = document.createElement('option');
          opt.value = code;
          opt.textContent = code + ' — ' + (symbols[code].description || '');
          el.appendChild(opt);
        });
      });

      // default selections
      document.getElementById('cur-from').value = 'USD';
      document.getElementById('cur-to').value = 'PKR';
      document.getElementById('gold-currency').value = 'USD';
      document.getElementById('loan-currency').value = 'USD';
    }

    // convert using API
    async function convert(amount, from, to){
      // Using convert endpoint
      const q = `${API_BASE}/convert?from=${encodeURIComponent(from)}&to=${encodeURIComponent(to)}&amount=${encodeURIComponent(amount)}`;
      const res = await fetch(q);
      const j = await res.json();
      if(j && typeof j.result !== 'undefined') return j.result;
      throw new Error('Conversion failed');
    }

    // --- Currency converter handlers ---
    document.getElementById('cur-convert').addEventListener('click', async ()=>{
      try{
        const amount = parseFloat(document.getElementById('cur-amount').value || 0) || 0;
        const from = document.getElementById('cur-from').value;
        const to = document.getElementById('cur-to').value;
        document.getElementById('cur-result').textContent = 'Converting…';
        const out = await convert(amount, from, to);
        document.getElementById('cur-result').textContent = `${amount} ${from} ≈ ${Number(out).toLocaleString(undefined, {maximumFractionDigits:6})} ${to}`;
      }catch(e){
        document.getElementById('cur-result').textContent = 'Error: ' + e.message;
      }
    });

    document.getElementById('cur-swap').addEventListener('click', ()=>{
      const a = document.getElementById('cur-from');
      const b = document.getElementById('cur-to');
      const tmp = a.value; a.value = b.value; b.value = tmp;
    });

    document.getElementById('cur-refresh').addEventListener('click', async ()=>{
      document.getElementById('cur-result').textContent = 'Refreshing symbols cache…';
      await populateCurrencySelectors(true);
      document.getElementById('cur-result').textContent = 'Symbols refreshed (cached).';
    });

    // --- Gold price handler ---
    document.getElementById('gold-get').addEventListener('click', async ()=>{
      try{
        const cur = document.getElementById('gold-currency').value;
        const unitOzEquivalent = parseFloat(document.getElementById('gold-unit').value);
        document.getElementById('gold-result').textContent = 'Fetching gold price…';
        // Get 1 XAU in target currency (convert endpoint)
        const perOz = await convert(1, 'XAU', cur); // 1 XAU -> target currency
        const price = Number(perOz) * unitOzEquivalent;
        document.getElementById('gold-result').textContent = `Gold (${unitOzEquivalent} oz) ≈ ${Number(price).toLocaleString(undefined,{maximumFractionDigits:2})} ${cur}`;
      }catch(e){
        document.getElementById('gold-result').textContent = 'Error: ' + e.message;
      }
    });

    // --- Loan / EMI ---
    function calculateEMI(principal, annualPercent, months){
      if(months <= 0) return {emi:0, total:0, interest:0};
      const r = (annualPercent/100)/12; // monthly rate
      if(r === 0){
        const emi = principal / months;
        return {emi, total: principal, interest: 0};
      }
      const pow = Math.pow(1+r, months);
      const emi = principal * r * pow / (pow - 1);
      const total = emi * months;
      const interest = total - principal;
      return {emi, total, interest};
    }

    document.getElementById('loan-calc').addEventListener('click', async ()=>{
      try{
        const principal = Number(document.getElementById('loan-amount').value || 0);
        const annual = Number(document.getElementById('loan-rate').value || 0);
        const months = Number(document.getElementById('loan-tenure').value || 0);
        const cur = document.getElementById('loan-currency').value;
        if(!principal || !months){ document.getElementById('loan-result').textContent = 'Please enter principal and tenure.'; return; }

        const res = calculateEMI(principal, annual, months);
        // present results in chosen currency (principal assumed in that currency)
        const emiStr = Number(res.emi).toLocaleString(undefined, {maximumFractionDigits:2});
        const totalStr = Number(res.total).toLocaleString(undefined, {maximumFractionDigits:2});
        const interestStr = Number(res.interest).toLocaleString(undefined, {maximumFractionDigits:2});
        document.getElementById('loan-result').innerHTML = `
          <div class="p-3 border rounded">
            <div><strong>Monthly EMI:</strong> ${emiStr} ${cur}</div>
            <div><strong>Total Payment:</strong> ${totalStr} ${cur}</div>
            <div><strong>Total Interest:</strong> ${interestStr} ${cur}</div>
          </div>
        `;
      }catch(e){
        document.getElementById('loan-result').textContent = 'Error: ' + e.message;
      }
    });

    // --- init ---
    (async ()=>{
      try{
        await populateCurrencySelectors(false);
      }catch(e){
        console.error('Init symbols failed', e);
        // fallback: minimal set
        const fallback = ['USD','EUR','GBP','PKR','INR','AED','SAR','JPY','AUD','CAD','XAU'];
        const fill = {};
        fallback.forEach(code => fill[code] = {description: code});
        localStorage.setItem('symbols_v1', JSON.stringify(fill));
        await populateCurrencySelectors(false);
      }
    })();

  </script>
</body>
</html>
