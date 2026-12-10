/**
 * Environmental Science Portfolio Template - Main Script
 *
 * Modules included:
 * 1. Project Data Store (edit this array to add/update your research projects)
 * 2. Project Rendering & Category Filtering
 * 3. Accessible Project Detail Modal
 * 4. Mobile Navigation & Active Scroll Spy
 * 5. Contact Form Validation
 */

// ---------------------------------------------------------------------------
// 1. Project Data Store
// ---------------------------------------------------------------------------
const PROJECTS = [
  {
    id: 'willamette-sensors',
    title: 'Real-Time Watershed Water Quality Network',
    category: 'hydrology',
    categoryLabel: 'Hydrology',
    year: '2025',
    location: 'Willamette Basin, OR',
    summary:
      'Deployed 18 low-cost telemetry stations to track dissolved oxygen, nitrate runoff, and thermal spikes during summer low-flow events.',
    methodology:
      'Combined continuous YSI EXO2 sonde readings with automated Python anomaly detection scripts and watershed runoff modeling in SWAT.',
    outcomes:
      'Identified three agricultural tributaries contributing 42% of dry-season nitrate load, informing targeted riparian buffer grants.',
    tools: ['Python', 'SWAT', 'Water Sondes', 'Time-Series'],
    reportUrl: '#'
  },
  {
    id: 'urban-heat-mapping',
    title: 'Urban Heat Island & Canopy Equity Atlas',
    category: 'gis',
    categoryLabel: 'GIS & Mapping',
    year: '2024',
    location: 'Portland Metro, OR',
    summary:
      'High-resolution land surface temperature and LiDAR tree-canopy mapping to prioritize municipal street-tree planting.',
    methodology:
      'Fused Landsat 9 thermal bands, NAIP imagery, and airborne LiDAR in Google Earth Engine and QGIS, overlaid with census vulnerability indices.',
    outcomes:
      'Adopted by the city urban forestry department to guide $3.2M in cooling-corridor investments across 12 heat-vulnerable neighborhoods.',
    tools: ['Google Earth Engine', 'QGIS', 'LiDAR', 'Leaflet'],
    reportUrl: '#'
  },
  {
    id: 'estuary-marsh-restoration',
    title: 'Tidal Marsh Carbon & Habitat Restoration',
    category: 'restoration',
    categoryLabel: 'Restoration',
    year: '2024',
    location: 'Tillamook Bay, OR',
    summary:
      'Five-year ecological monitoring of 650 acres of reconnected tidal wetlands, measuring blue carbon accumulation and juvenile salmonid habitat.',
    methodology:
      'Collected 120 sediment cores for loss-on-ignition carbon analysis alongside quarterly drone photogrammetry and eDNA water sampling.',
    outcomes:
      'Documented a 3.4x increase in native sedge cover and an estimated 1,900 metric tons of CO2e sequestered annually.',
    tools: ['R (sf/terra)', 'Soil Coring', 'UAV Mapping', 'eDNA'],
    reportUrl: '#'
  },
  {
    id: 'wildfire-sediment',
    title: 'Post-Wildfire Erosion & Reservoir Risk Model',
    category: 'hydrology',
    categoryLabel: 'Hydrology',
    year: '2023',
    location: 'Cascade Foothills, WA',
    summary:
      'Spatial erosion modeling to forecast debris flows and drinking-water turbidity risks following high-severity forest fires.',
    methodology:
      'Derived burn severity (dNBR) from Sentinel-2 imagery and ran hillslope erosion simulations across 9 municipal drinking water catchments.',
    outcomes:
      'Enabled water utilities to pre-stage filtration upgrades and prioritize 140 miles of contour-felling erosion controls.',
    tools: ['ArcGIS Pro', 'Sentinel-2', 'HEC-RAS', 'Python'],
    reportUrl: '#'
  },
  {
    id: 'coastal-climate-plan',
    title: 'Municipal Sea-Level Rise Adaptation Plan',
    category: 'climate',
    categoryLabel: 'Climate Policy',
    year: '2023',
    location: 'Olympic Peninsula, WA',
    summary:
      'Scenario-based coastal inundation assessment and nature-based shoreline adaptation roadmap for three rural coastal towns.',
    methodology:
      'Integrated NOAA intermediate-high sea-level rise projections with storm-surge return intervals and stakeholder workshops.',
    outcomes:
      'Delivered a phased 30-year adaptation framework prioritizing living shorelines over hardened seawalls.',
    tools: ['GIS Modeling', 'NEPA Policy', 'Stakeholder Workshops'],
    reportUrl: '#'
  },
  {
    id: 'pollinator-corridors',
    title: 'Riparian Pollinator Corridor Connectivity',
    category: 'restoration',
    categoryLabel: 'Restoration',
    year: '2022',
    location: 'Puget Sound Lowlands, WA',
    summary:
      'Evaluated native bee diversity and floral connectivity across 22 restored streamside meadow sites.',
    methodology:
      'Conducted standardized transect surveys across three field seasons and modeled landscape resistance using Circuitscape.',
    outcomes:
      'Produced a regional native seed-mix guide now used by four county conservation districts.',
    tools: ['R', 'Field Surveys', 'Circuitscape', 'Botany'],
    reportUrl: '#'
  }
];

// ---------------------------------------------------------------------------
// 2. Project Rendering & Filtering
// ---------------------------------------------------------------------------
function renderProjects(filter = 'all') {
  const grid = document.getElementById('projects-grid');
  if (!grid) return;

  const filtered =
    filter === 'all'
      ? PROJECTS
      : PROJECTS.filter((project) => project.category === filter);

  grid.innerHTML = filtered
    .map(
      (project) => `
      <article class="project-card">
        <div class="project-meta">
          <span class="project-badge">${project.categoryLabel}</span>
          <span class="project-year">${project.year}</span>
        </div>
        <h3>${project.title}</h3>
        <p>${project.summary}</p>
        <ul class="project-tools" aria-label="Tools and methods">
          ${project.tools.map((tool) => `<li>${tool}</li>`).join('')}
        </ul>
        <button class="project-details-btn" type="button" data-project-id="${project.id}">
          View Case Study &rarr;
        </button>
      </article>
    `
    )
    .join('');

  // Attach click listeners to each newly rendered "View Case Study" button
  grid.querySelectorAll('.project-details-btn').forEach((btn) => {
    btn.addEventListener('click', () => openProjectModal(btn.dataset.projectId));
  });
}

function initProjectFilters() {
  const buttons = document.querySelectorAll('.filter-btn');
  buttons.forEach((button) => {
    button.addEventListener('click', () => {
      buttons.forEach((b) => {
        b.classList.remove('active');
        b.setAttribute('aria-pressed', 'false');
      });
      button.classList.add('active');
      button.setAttribute('aria-pressed', 'true');
      renderProjects(button.dataset.filter);
    });
  });
}

// ---------------------------------------------------------------------------
// 3. Accessible Project Detail Modal
// ---------------------------------------------------------------------------
let lastFocusedElement = null;

function openProjectModal(projectId) {
  const project = PROJECTS.find((p) => p.id === projectId);
  const modal = document.getElementById('project-modal');
  const modalBody = document.getElementById('modal-body');
  if (!project || !modal || !modalBody) return;

  lastFocusedElement = document.activeElement;

  modalBody.innerHTML = `
    <div class="project-meta">
      <span class="project-badge">${project.categoryLabel}</span>
      <span class="project-year">${project.location} &bull; ${project.year}</span>
    </div>
    <h2 id="modal-title">${project.title}</h2>
    <p>${project.summary}</p>

    <h3 class="modal-section-title">Methodology</h3>
    <p>${project.methodology}</p>

    <h3 class="modal-section-title">Key Outcomes</h3>
    <p>${project.outcomes}</p>

    <h3 class="modal-section-title">Tools &amp; Methods</h3>
    <ul class="project-tools">
      ${project.tools.map((tool) => `<li>${tool}</li>`).join('')}
    </ul>

    <div style="margin-top: 1.5rem;">
      <a href="${project.reportUrl}" class="btn btn-primary">Read Technical Summary</a>
    </div>
  `;

  modal.hidden = false;
  document.body.style.overflow = 'hidden';
  document.getElementById('modal-close')?.focus();
}

function closeProjectModal() {
  const modal = document.getElementById('project-modal');
  if (!modal || modal.hidden) return;

  modal.hidden = true;
  document.body.style.overflow = '';
  if (lastFocusedElement) {
    lastFocusedElement.focus();
  }
}

function initModal() {
  const modal = document.getElementById('project-modal');
  const closeBtn = document.getElementById('modal-close');

  closeBtn?.addEventListener('click', closeProjectModal);

  // Close when clicking the backdrop outside the dialog
  modal?.addEventListener('click', (event) => {
    if (event.target === modal) {
      closeProjectModal();
    }
  });

  // Close on Escape key
  document.addEventListener('keydown', (event) => {
    if (event.key === 'Escape') {
      closeProjectModal();
    }
  });
}

// ---------------------------------------------------------------------------
// 4. Mobile Navigation & Scroll Spy
// ---------------------------------------------------------------------------
function initNavigation() {
  const toggle = document.getElementById('nav-toggle');
  const menu = document.getElementById('nav-menu');
  const navLinks = document.querySelectorAll('.nav-link');

  toggle?.addEventListener('click', () => {
    const isOpen = menu.classList.toggle('open');
    toggle.setAttribute('aria-expanded', String(isOpen));
  });

  // Close mobile menu after clicking a link
  navLinks.forEach((link) => {
    link.addEventListener('click', () => {
      menu?.classList.remove('open');
      toggle?.setAttribute('aria-expanded', 'false');
    });
  });

  // Highlight active section in navbar while scrolling
  const sections = document.querySelectorAll('main section[id]');
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          const id = entry.target.getAttribute('id');
          navLinks.forEach((link) => {
            link.classList.toggle('active', link.getAttribute('href') === `#${id}`);
          });
        }
      });
    },
    { rootMargin: '-35% 0px -55% 0px' }
  );

  sections.forEach((section) => observer.observe(section));
}

// ---------------------------------------------------------------------------
// 5. Contact Form Validation
// ---------------------------------------------------------------------------
function initContactForm() {
  const form = document.getElementById('contact-form');
  if (!form) return;

  const nameInput = document.getElementById('name');
  const emailInput = document.getElementById('email');
  const messageInput = document.getElementById('message');
  const statusEl = document.getElementById('form-status');

  const setError = (id, msg) => {
    const el = document.getElementById(id);
    if (el) el.textContent = msg;
  };

  form.addEventListener('submit', (event) => {
    event.preventDefault();
    let isValid = true;

    // Clear previous errors
    setError('name-error', '');
    setError('email-error', '');
    setError('message-error', '');
    statusEl.textContent = '';

    if (!nameInput.value.trim()) {
      setError('name-error', 'Please enter your name.');
      isValid = false;
    }

    const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailPattern.test(emailInput.value.trim())) {
      setError('email-error', 'Please enter a valid email address.');
      isValid = false;
    }

    if (messageInput.value.trim().length < 10) {
      setError('message-error', 'Please enter a message (at least 10 characters).');
      isValid = false;
    }

    if (!isValid) return;

    // Demo feedback (replace with Formspree, Netlify Forms, or your own backend endpoint)
    statusEl.textContent = 'Thank you! Your message has been validated and is ready to send.';
    form.reset();
  });
}

// ---------------------------------------------------------------------------
// 6. Initialize on DOM Ready
// ---------------------------------------------------------------------------
document.addEventListener('DOMContentLoaded', () => {
  const yearEl = document.getElementById('current-year');
  if (yearEl) yearEl.textContent = new Date().getFullYear();

  renderProjects('all');
  initProjectFilters();
  initModal();
  initNavigation();
  initContactForm();
});
