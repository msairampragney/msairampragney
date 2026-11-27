<p align="center">
  <img src="assets/header.svg" width="100%" alt="Developer banner"/>
</p>

<svg xmlns="http://www.w3.org/2000/svg" width="1500" height="420" viewBox="0 0 1500 420">
  <defs>
    <linearGradient id="bg" x2="1" y2="1">
      <stop stop-color="#050B18"/>
      <stop offset=".55" stop-color="#0B1930"/>
      <stop offset="1" stop-color="#07101F"/>
    </linearGradient>
    <linearGradient id="blue">
      <stop stop-color="#00D9FF"/>
      <stop offset="1" stop-color="#397DFF"/>
    </linearGradient>
    <filter id="glow">
      <feGaussianBlur stdDeviation="4" result="b"/>
      <feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
    <pattern id="grid" width="35" height="35" patternUnits="userSpaceOnUse">
      <path d="M35 0H0V35" fill="none" stroke="#24466B" opacity=".3"/>
    </pattern>
  </defs>

  <rect width="1500" height="420" rx="18" fill="url(#bg)"/>
  <rect width="1500" height="420" rx="18" fill="url(#grid)"/>

  <circle cx="1150" cy="130" r="230" fill="#087CFF" opacity=".08">
    <animate attributeName="r" values="210;250;210" dur="7s" repeatCount="indefinite"/>
  </circle>

  <!-- Moving circuit lines -->
  <g fill="none" stroke="url(#blue)" stroke-width="2" opacity=".55">
    <path d="M0 90H210L250 130H390">
      <animate attributeName="stroke-dasharray" values="0 500;500 0" dur="5s" repeatCount="indefinite"/>
    </path>
    <path d="M1500 85H1320L1280 125H1160">
      <animate attributeName="stroke-dashoffset" values="0;-250;0" dur="6s" repeatCount="indefinite"/>
    </path>
    <path d="M1500 330H1360L1320 290H1220"/>
  </g>

  <!-- Floating particles -->
  <g fill="#00D9FF" filter="url(#glow)">
    <circle cx="250" cy="130" r="3">
      <animate attributeName="opacity" values=".2;1;.2" dur="2s" repeatCount="indefinite"/>
    </circle>
    <circle cx="1280" cy="125" r="3">
      <animate attributeName="opacity" values="1;.2;1" dur="3s" repeatCount="indefinite"/>
    </circle>
    <circle cx="1160" cy="290" r="3">
      <animate attributeName="cy" values="290;270;290" dur="4s" repeatCount="indefinite"/>
    </circle>
  </g>

  <!-- Left terminal -->
  <g transform="translate(75 125)">
    <rect width="300" height="170" rx="12" fill="#080F1D" stroke="#245078"/>
    <path d="M0 36H300" stroke="#245078"/>
    <circle cx="18" cy="18" r="4" fill="#FF625A"/>
    <circle cx="34" cy="18" r="4" fill="#FFBD4A"/>
    <circle cx="50" cy="18" r="4" fill="#28C840"/>
    <g font-family="monospace" font-size="13">
      <text x="18" y="67" fill="#00D9FF">$ whoami</text>
      <text x="18" y="91" fill="#A9C7E8">developer</text>
      <text x="18" y="120" fill="#00D9FF">$ git status</text>
      <text x="18" y="144" fill="#A9C7E8">building something...</text>
      <rect x="190" y="134" width="8" height="13" fill="#00D9FF">
        <animate attributeName="opacity" values="1;0;1" dur="1s" repeatCount="indefinite"/>
      </rect>
    </g>
  </g>

  <!-- Right code panel -->
  <g transform="translate(1120 135)">
    <rect width="300" height="155" rx="12" fill="#080F1D" stroke="#245078"/>
    <path d="M0 35H300" stroke="#245078"/>
    <text x="17" y="23" fill="#8CAACB" font-family="monospace" font-size="12">developer.py</text>
    <g font-family="monospace" font-size="13">
      <text x="18" y="68" fill="#C792EA">while</text>
      <text x="62" y="68" fill="#A9C7E8"> learning:</text>
      <text x="32" y="94" fill="#82AAFF">build()</text>
      <text x="32" y="118" fill="#82AAFF">improve()</text>
      <text x="32" y="140" fill="#00D9FF">repeat()</text>
    </g>
  </g>

  <!-- Main name -->
  <g text-anchor="middle">
    <text x="750" y="195" fill="#F0F6FF"
      font-family="Arial, sans-serif" font-size="43"
      font-weight="700" letter-spacing="3">
      SAI RAM PRAGNEY
    </text>
    <text x="750" y="250" fill="url(#blue)"
      font-family="Arial, sans-serif" font-size="43"
      font-weight="700" letter-spacing="3">
      MURIKIPUDI
    </text>
    <rect x="590" y="275" width="320" height="2" fill="url(#blue)">
      <animate attributeName="width" values="180;320;180" dur="5s" repeatCount="indefinite"/>
      <animate attributeName="x" values="660;590;660" dur="5s" repeatCount="indefinite"/>
    </rect>
  </g>

  <text x="750" y="350" text-anchor="middle"
    fill="#7896B8" font-family="monospace" font-size="13"
    letter-spacing="4">CODE  /  BUILD  /  LEARN  /  REPEAT</text>

  <path d="M0 410H1500" stroke="#183453"/>
  <path d="M0 410H420" stroke="url(#blue)" stroke-width="2"/>
</svg>

<p align="center">
  <img src="assets/footer.svg" width="100%" alt="Closing banner"/>
</p>

<svg xmlns="http://www.w3.org/2000/svg" width="1500" height="170" viewBox="0 0 1500 170">
  <defs>
    <linearGradient id="bg" x2="1" y2="0">
      <stop stop-color="#050B18"/>
      <stop offset=".5" stop-color="#0B1930"/>
      <stop offset="1" stop-color="#050B18"/>
    </linearGradient>
    <linearGradient id="line">
      <stop stop-color="#00D9FF"/>
      <stop offset="1" stop-color="#397DFF"/>
    </linearGradient>
  </defs>

  <rect width="1500" height="170" rx="14" fill="url(#bg)"/>

  <path d="M0 35H1500M0 135H1500" stroke="#173453" opacity=".8"/>

  <!-- Animated light sweep -->
  <rect x="-200" y="34" width="200" height="2" fill="url(#line)">
    <animate attributeName="x" values="-200;1500" dur="6s" repeatCount="indefinite"/>
  </rect>

  <!-- Technical traces -->
  <g stroke="#087CFF" fill="none" opacity=".5">
    <path d="M0 70H160L190 100H310"/>
    <path d="M1500 70H1350L1320 100H1200"/>
    <path d="M0 110H100L125 85H220"/>
    <path d="M1500 110H1400L1375 85H1280"/>
  </g>

  <g fill="#00D9FF">
    <circle cx="310" cy="100" r="3">
      <animate attributeName="opacity" values=".2;1;.2" dur="2s" repeatCount="indefinite"/>
    </circle>
    <circle cx="1200" cy="100" r="3">
      <animate attributeName="opacity" values="1;.2;1" dur="2.5s" repeatCount="indefinite"/>
    </circle>
  </g>

  <text x="750" y="83" text-anchor="middle"
    font-family="Arial, sans-serif" font-size="19"
    letter-spacing="5" fill="#DCEBFF">
    END OF TRANSMISSION
  </text>

  <text x="750" y="112" text-anchor="middle"
    font-family="monospace" font-size="11"
    letter-spacing="3" fill="#00CFFF">
    KEEP BUILDING
  </text>
</svg>
