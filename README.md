[digital_marketing_agency_one_page_website (1).html](https://github.com/user-attachments/files/21820055/digital_marketing_agency_one_page_website.1.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>ADVantage — Digital Marketing That Grows Revenue</title>
  <meta name="description" content="ADVantage is a full‑service digital marketing agency delivering SEO, PPC, social media, content, and web design that grows revenue for small and mid‑size businesses." />
  <meta property="og:title" content="ADVantage — Digital Marketing That Grows Revenue" />
  <meta property="og:description" content="SEO, PPC, social media, content, and web design that actually move the needle." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://your-domain.com" />
  <meta property="og:image" content="/file_00000000f9186243884ae1d62bed48e3.png" />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    body {
      margin: 0;
      font-family: 'Inter', sans-serif;
      background-color: #0a0a0a;
      color: #f0f0f0;
    }
    header, footer {
      background-color: #000;
      color: #00aaff;
      padding: 16px;
    }
    header .brand, footer .brand {
      display: flex;
      align-items: center;
      font-weight: 700;
      font-size: 1.25rem;
    }
    header .brand span, footer .brand span {
      margin-left: 8px;
    }
    a {
      color: #00aaff;
      text-decoration: none;
    }
    a:hover {
      text-decoration: underline;
    }
    .btn {
      display: inline-block;
      padding: 12px 20px;
      border-radius: 6px;
      border: none;
      cursor: pointer;
      font-weight: 600;
    }
    .btn-primary {
      background-color: #00aaff;
      color: #fff;
      transition: background 0.3s ease;
    }
    .btn-primary:hover {
      background-color: #0088cc;
    }
    .card {
      background: #111;
      border: 1px solid #222;
      border-radius: 12px;
      padding: 20px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.5);
    }
    h2, h3, h4 {
      color: #00aaff;
    }
    .muted {
      color: #aaa;
    }
    footer {
      margin-top: 40px;
    }
  </style>
  <script>
    document.addEventListener('DOMContentLoaded', () => {
      document.querySelectorAll('a[href^="#"]').forEach(a => {
        a.addEventListener('click', e => {
          const href = a.getAttribute('href');
          if(href && href.length > 1){
            e.preventDefault();
            document.querySelector(href).scrollIntoView({behavior:'smooth'});
          }
        })
      })

      const demoForm = document.getElementById('contact-form');
      demoForm?.addEventListener('submit', (e) => {
        e.preventDefault();
        const btn = demoForm.querySelector('button');
        btn.disabled = true; btn.textContent = 'Sending…';
        setTimeout(() => {
          btn.disabled = false; btn.textContent = 'Request Free Audit';
          alert('Thanks! We\'ll be in touch within 24 hours.');
          demoForm.reset();
        }, 800)
      })
    })
  </script>
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "LocalBusiness",
    "name": "ADVantage",
    "url": "https://your-domain.com",
    "image": "/file_00000000f9186243884ae1d62bed48e3.png",
    "telephone": "6232524249",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "Dewas M.P",
      "addressLocality": "Dewas",
      "addressRegion": "M.P",
      "postalCode": "00000",
      "addressCountry": "IN"
    },
    "sameAs": ["https://www.linkedin.com/"],
    "description": "Full‑service digital marketing agency: SEO, PPC, social, content, CRO, and web design.",
    "founder": {
      "@type": "Person",
      "name": "Kuldeep Vishwakarma"
    }
  }
  </script>
</head>
<body>
  <header>
    <div class="container brand">
      <img src="/file_00000000f9186243884ae1d62bed48e3.png" alt="ADVantage logo" style="height:40px" />
      <span>ADVantage</span>
    </div>
  </header>

  <main id="top">
    <!-- Sections remain unchanged -->

    <section id="contact">
      <div class="container">
        <div class="section-head">
          <div>
            <h2>Tell us about your goals</h2>
            <p>Prefer email? Contact <a href="mailto:advantage469@gmail.com">advantage469@gmail.com</a></p>
          </div>
        </div>
        <div class="grid">
          <form id="contact-form" class="card">
            <!-- form fields unchanged -->
            <button class="btn btn-primary" type="submit">Request Free Audit</button>
            <p class="small">We’ll get back within 1 business day.</p>
          </form>

          <aside class="card">
            <h3 style="margin-top:0">Why brands pick ADVantage</h3>
            <ul>
              <li>Channel experts, not generalists</li>
              <li>Clear sprint‑based execution</li>
              <li>Revenue‑aligned reporting</li>
              <li>Month‑to‑month flexibility</li>
            </ul>
            <div style="height:12px"></div>
            <h4>Founder</h4>
            <p class="muted">Kuldeep Vishwakarma</p>
            <h4>Address</h4>
            <p class="muted">Dewas, M.P, India</p>
            <h4>Hours</h4>
            <p class="muted">Mon–Fri · 9:00–18:00</p>
          </aside>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container footgrid">
      <div>
        <div class="brand" style="margin-bottom:8px">
          <img src="/file_00000000f9186243884ae1d62bed48e3.png" alt="ADVantage logo" style="height:30px" />
          <span>ADVantage</span>
        </div>
        <p class="small">© <span id="year"></span> ADVantage. All rights reserved.</p>
      </div>
      <div>
        <strong>Company</strong>
        <p class="small">
          <a href="#services">Services</a><br>
          <a href="#work">Results</a><br>
          <a href="#pricing">Pricing</a>
        </p>
      </div>
      <div>
        <strong>Contact</strong>
        <p class="small">
          advantage469@gmail.com<br>
          6232524249
        </p>
      </div>
    </div>
    <script>document.getElementById('year').textContent = new Date().getFullYear();</script>
  </footer>
</body>
</html>
