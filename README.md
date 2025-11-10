<!doctype html>
<html lang="hi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Raj Digital Mitra — Rajasthan Government Online Services Center</title>
  <meta name="description" content="Raj Digital Mitra - Citizen Services (Rajasthan). Caste, Mool Niwas, PAN, PCC aur Bill help. Upload documents & receive result on WhatsApp."/>
  <style>
    /* Simple blue/light theme */
    :root{
      --bg:#f6fbff; --card:#ffffff; --accent:#0ea5e9; --muted:#475569;
      --shadow: 0 6px 18px rgba(15,23,42,0.08);
      --radius:12px;
    }
    *{box-sizing:border-box}
    body{font-family:Inter, system-ui, Arial; margin:0; background:var(--bg); color:#042b3f; -webkit-font-smoothing:antialiased}
    .wrap{max-width:980px;margin:28px auto;padding:20px;}
    header{display:flex;align-items:center;gap:16px}
    .logo{background:linear-gradient(135deg,var(--accent),#60a5fa);color:white;padding:8px 12px;border-radius:10px;font-weight:800}
    h1{margin:0;font-size:20px}
    .tag{color:var(--muted);margin-top:6px}
    .grid{display:grid;grid-template-columns:repeat(2,1fr);gap:14px;margin-top:18px}
    .card{background:var(--card);padding:14px;border-radius:var(--radius);box-shadow:var(--shadow);border:1px solid rgba(3,7,18,0.03)}
    .card h3{margin:0 0 8px;font-size:16px}
    .small{font-size:13px;color:var(--muted)}
    .btn{display:inline-block;padding:10px 12px;border-radius:10px;border:none;background:linear-gradient(90deg,var(--accent),#38bdf8);color:white;font-weight:700;cursor:pointer;text-decoration:none}
    .btn-ghost{background:transparent;border:1px solid #dbeafe;color:var(--accent)}
    .row{display:flex;gap:10px;align-items:center;flex-wrap:wrap}
    .footer{margin-top:26px;padding:18px;border-radius:10px;background:#e6f6ff;color:#063047}
    form .field{margin-top:10px}
    input, select, textarea{width:100%;padding:8px;border-radius:8px;border:1px solid #e6eef7;background:transparent}
    @media(max-width:820px){ .grid{grid-template-columns:1fr} }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="logo">RajDM</div>
      <div>
        <h1>Raj Digital Mitra</h1>
        <div class="tag">Rajasthan Government Online Services Center</div>
      </div>
    </header>

    <!-- HERO / CTA -->
    <section style="margin-top:18px" class="card">
      <div style="display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap">
        <div>
          <div style="font-weight:700;font-size:18px">Citizen Services (Rajasthan)</div>
          <div class="small" style="margin-top:6px">Online apply, update aur document verification — result direct WhatsApp par.</div>
        </div>
        <div class="row">
          <!-- WhatsApp prefilled chat (replace WA_NUMBER) -->
          <a id="waChatNow" class="btn" href="#" onclick="openWhatsAppPad()">WhatsApp Chat Now</a>
          <a class="btn-ghost" href="#services">View Services</a>
        </div>
      </div>
    </section>

    <!-- SERVICES GRID -->
    <section id="services" class="grid">
      <div class="card">
        <h3>Caste Certificate <span class="small">(OBC / SC / ST / General)</span></h3>
        <div class="small">SC/ ST/ OBC / General caste certificate banwana hai? Documents upload karein aur ₹99 pay karke process start karein.</div>
        <div style="margin-top:12px" class="row">
          <!-- Replace RAZORPAY_LINK_CASTE -->
          <a id="castePay" class="btn" href="RAZORPAY_LINK_CASTE">Pay ₹99</a>
          <a class="btn-ghost" href="#" onclick="startWhatsApp('Caste Certificate')">Upload Docs</a>
        </div>
      </div>

      <div class="card">
        <h3>Mool Niwas / Bonafide</h3>
        <div class="small">Rajasthan mool niwas ya bonafide certificate ke liye upload karein. Service charge ₹99.</div>
        <div style="margin-top:12px" class="row">
          <a id="moolPay" class="btn" href="RAZORPAY_LINK_MOOL">Pay ₹99</a>
          <a class="btn-ghost" href="#" onclick="startWhatsApp('Mool Niwas / Bonafide')">Upload Docs</a>
        </div>
      </div>

      <div class="card">
        <h3>Electricity / Other Bill (FREE)</h3>
        <div class="small">Light / Pani / Mobile recharge ke liye koi charge nahi. Bill details bhejein, hum aapko help karenge — free of cost.</div>
        <div style="margin-top:12px" class="row">
          <a class="btn" href="#" onclick="startWhatsApp('Bill Payment (FREE)')">Send Bill (WhatsApp)</a>
        </div>
      </div>

      <div class="card">
        <h3>PAN Card (New / Correction)</h3>
        <div class="small">Naya PAN apply ya correction — hum help karenge. Service charge ₹199.</div>
        <div style="margin-top:12px" class="row">
          <a id="panPay" class="btn" href="RAZORPAY_LINK_PAN">Pay ₹199</a>
          <a class="btn-ghost" href="#" onclick="startWhatsApp('PAN Card Apply')">Upload Docs</a>
        </div>
      </div>

      <div class="card">
        <h3>Police Character Certificate (PCC)</h3>
        <div class="small">Police Character Certificate process — service charge ₹299. Hum aapko guide kar ke final document WhatsApp par bhejenge.</div>
        <div style="margin-top:12px" class="row">
          <a id="pccPay" class="btn" href="RAZORPAY_LINK_PCC">Pay ₹299</a>
          <a class="btn-ghost" href="#" onclick="startWhatsApp('Police Character Certificate (PCC)')">Upload Docs</a>
        </div>
      </div>
    </section>

    <!-- UPLOAD / QUICK FORM -->
    <section style="margin-top:18px" class="card">
      <h3>Upload Your Documents</h3>
      <div class="small">Form fill karke submit karne par WhatsApp chat open hoga — waha aap file attach kar ke bhej sakte ho. (Google Sites par direct upload backend ke bina possible nahi, isliye WhatsApp flow use kar rahe hain.)</div>

      <form id="uploadForm" onsubmit="submitForm(event)" style="margin-top:12px">
        <div class="field">
          <label class="small">Full Name</label>
          <input id="name" required placeholder="Aapka naam" />
        </div>
        <div class="field">
          <label class="small">Mobile (WhatsApp number)</label>
          <input id="mobile" required placeholder="9XXXXXXXXX" />
        </div>
        <div class="field">
          <label class="small">Service</label>
          <select id="serviceSelect">
            <option>Caste Certificate</option>
            <option>Mool Niwas / Bonafide</option>
            <option>Bill Payment (FREE)</option>
            <option>PAN Card Apply</option>
            <option>Police Character Certificate</option>
          </select>
        </div>
        <div class="field">
          <label class="small">Message (optional)</label>
          <textarea id="message" rows="3" placeholder="Additional info / address"></textarea>
        </div>

        <div style="margin-top:12px" class="row">
          <button class="btn" type="submit">Send via WhatsApp</button>
          <a class="btn-ghost" href="#" onclick="openWhatsAppPad()">WhatsApp Chat</a>
        </div>
        <div style="margin-top:10px" class="small">Note: Jab aap form submit karenge to WhatsApp chat open hoga — waha file attach karke aap document bhej sakte ho. Hum file aane par process start kar denge.</div>
      </form>
    </section>

    <!-- FOOTER -->
    <section class="footer">
      <div style="display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap">
        <div>
          <div style="font-weight:700">Raj Digital Mitra</div>
          <div class="small">Kota Rajasthan 324002</div>
          <div class="small">Email: rajdigitalmitra@gmail.com</div>
        </div>
        <div style="text-align:right">
          <div class="small">WhatsApp: <strong>+91 7597871315</strong></div>
          <div style="margin-top:8px">
            <a class="btn" href="#" onclick="openWhatsAppPad()">Chat on WhatsApp</a>
          </div>
        </div>
      </div>
    </section>

  </div>

<script>
  // ===== Replace WA_NUMBER with your number (country code + without +)
  const WA_NUMBER = "917597871315"; // <- change if needed

  function openWhatsAppPad(){
    // default message
    const text = encodeURIComponent("Namaste! I want to contact Raj Digital Mitra regarding services.");
    window.open(`https://wa.me/${WA_NUMBER}?text=${text}`, "_blank");
  }

  function startWhatsApp(serviceName){
    const text = encodeURIComponent("Namaste! I want to start service: " + serviceName + ". Please guide. Name: ");
    window.open(`https://wa.me/${WA_NUMBER}?text=${text}`, "_blank");
  }

  function submitForm(e){
    e.preventDefault();
    const name = document.getElementById('name').value.trim();
    const mob = document.getElementById('mobile').value.trim();
    const service = document.getElementById('serviceSelect').value;
    const msg = document.getElementById('message').value.trim();

    const full = `Namaste, I want to apply for: ${service}\nName: ${name}\nMobile: ${mob}\nDetails: ${msg}\n\nPlease tell me where to attach documents.`;
    const text = encodeURIComponent(full);
    window.open(`https://wa.me/${WA_NUMBER}?text=${text}`, "_blank");
  }

  // NOTE: Payment links placeholders - replace these hrefs with the actual Razorpay links
  // Example after creating links in Razorpay dashboard:
  // document.getElementById('castePay').href = "https://rzp.io/l/XXXX";
  // Similarly for other IDs: moolPay, panPay, pccPay
</script>
</body>
</html>
