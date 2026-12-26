```html
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SIPINTAR — Smart School Examination Platform</title>
  <!-- Favicon SVG Line Art Orangutan -->
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64' fill='none' stroke='%23245C4A' stroke-width='3' stroke-linecap='round' stroke-linejoin='round'%3E%3Ccircle cx='13' cy='31' r='5.5'/%3E%3Ccircle cx='51' cy='31' r='5.5'/%3E%3Cpath d='M18 28c0-10.5 6-16.5 14-16.5S46 17.5 46 28v8c0 10-6 16-14 16s-14-6-14-16v-8z'/%3E%3Cpath d='M21.5 31c0-5 4.8-8.5 10.5-8.5s10.5 3.5 10.5 8.5'/%3E%3Ccircle cx='25.5' cy='29.5' r='1.8' fill='%23245C4A' stroke='none'/%3E%3Ccircle cx='38.5' cy='29.5' r='1.8' fill='%23245C4A' stroke='none'/%3E%3Cpath d='M27.5 41.5c1.3 1.7 2.8 2.5 4.5 2.5s3.2-.8 4.5-2.5'/%3E%3C/svg%3E" />

  <!-- Google Fonts: Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: { sans: ['"Plus Jakarta Sans"', 'ui-sans-serif', 'system-ui'] },
          colors: {
            forest: { DEFAULT: '#245C4A', light: '#2E735D', dark: '#1A4537', soft: '#E8F1ED' },
            sage: { DEFAULT: '#A8C7B5', light: '#DCEAE1', dark: '#6B8E7A' },
            warm: { DEFAULT: '#F7F8F5', dark: '#121815' },
            charcoal: { DEFAULT: '#252B28', muted: '#5C6660' },
            amberaccent: { DEFAULT: '#E9A45B', soft: '#FDF2E6' },
            softred: { DEFAULT: '#E05252', soft: '#FCECEC' },
          },
          boxShadow: {
            soft: '0 14px 36px -14px rgba(36, 92, 74, 0.16)',
            card: '0 6px 20px -8px rgba(37, 43, 40, 0.08)',
          },
        },
      },
    };
  </script>

  <!-- Chart.js CDN -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js"></script>

  <style>
    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes softPulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.82; transform: scale(1.03); }
    }
    .animate-fade-in { animation: fadeInUp 0.28s cubic-bezier(0.22, 1, 0.36, 1) forwards; }
    .timer-danger { animation: softPulse 1.3s ease-in-out infinite; }
    .btn-fx { transition: transform 0.14s ease, box-shadow 0.2s ease, background-color 0.2s ease, color 0.2s ease; }
    .btn-fx:active { transform: scale(0.95); }
    .card-fx { transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.22s ease, border-color 0.22s ease; }
    .card-fx:hover { transform: translateY(-2px); box-shadow: 0 16px 30px -14px rgba(36, 92, 74, 0.2); }
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: rgba(168, 199, 181, 0.65); border-radius: 999px; }
    .dark ::-webkit-scrollbar-thumb { background: rgba(107, 142, 122, 0.45); }
  </style>
</head>
<body class="bg-warm dark:bg-warm-dark text-charcoal dark:text-slate-100 font-sans antialiased selection:bg-sage selection:text-forest-dark min-h-screen transition-colors duration-300">

  <!-- Toast Container -->
  <div id="toast-container" class="fixed top-4 right-4 z-[95] flex flex-col gap-2.5 max-w-sm w-[calc(100vw-2rem)] pointer-events-none"></div>

  <!-- Global Modal Container -->
  <div id="modal-root" class="fixed inset-0 z-[80] hidden items-center justify-center p-4 bg-black/50 backdrop-blur-sm">
    <div id="modal-box" class="bg-white dark:bg-[#1B2420] rounded-3xl shadow-2xl border border-slate-200/80 dark:border-white/10 w-full max-w-lg max-h-[90vh] overflow-y-auto animate-fade-in"></div>
  </div>

  <!-- Fullscreen Anti-Cheat Violation Overlay -->
  <div id="violation-overlay" class="fixed inset-0 z-[100] hidden items-center justify-center p-4 bg-red-950/90 backdrop-blur-md"></div>

  <!-- Root App Container -->
  <div id="app" class="min-h-screen"></div>

  <script>
    /* =====================================================================
       SIPINTAR — FINAL SINGLE-FILE ARCHITECTURE
       ===================================================================== */
    const DB_KEY = 'SIPINTAR_FINAL_V3';
    const SESSION_KEY = 'SIPINTAR_SESSION_V3';
    const THEME_KEY = 'SIPINTAR_THEME_V3';
    const CLASSES_LIST = ['9A', '9B', '9C', '9D', '9E', '9F', '9G', '9H'];

    // Ikon SVG Garis Minimalis (Pengganti Emoji/Stiker)
    const ICONS = {
      home: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 10.5 12 3l9 7.5"/><path d="M5 9.5V20h14V9.5"/></svg>`,
      calendar: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="17" rx="3"/><path d="M8 2v4M16 2v4M3 10h18"/></svg>`,
      edit: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 20h9"/><path d="M16.5 3.5a2.1 2.1 0 0 1 3 3L7 19l-4 1 1-4Z"/></svg>`,
      book: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg>`,
      award: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="6"/><path d="M8.5 13.5 7 22l5-3 5 3-1.5-8.5"/></svg>`,
      chart: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 3v18h18"/><path d="M7 15v3M12 10v8M17 6v12"/></svg>`,
      shield: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>`,
      settings: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09a1.65 1.65 0 0 0-1-1.51 1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09a1.65 1.65 0 0 0 1.51-1 1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33h.01a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82v.01a1.65 1.65 0 0 0 1.51 1H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>`,
      user: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="4"/><path d="M4 20c0-4 3.6-7 8-7s8 3 8 7"/></svg>`,
      users: `<svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M22 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>`,
      check: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg>`,
      clock: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></svg>`,
      sun: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M6.34 17.66l-1.41 1.41M19.07 4.93l-1.41 1.41"/></svg>`,
      moon: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg>`,
      logout: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><path d="M16 17l5-5-5-5"/><path d="M21 12H9"/></svg>`,
      plus: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M12 5v14M5 12h14"/></svg>`,
      trash: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 6h18"/><path d="M8 6V4h8v2"/><path d="M19 6l-1 14H6L5 6"/></svg>`,
      alert: `<svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M10.29 3.86 1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"/><path d="M12 9v4M12 17h.01"/></svg>`,
      menu: `<svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M4 7h16M4 12h16M4 17h16"/></svg>`,
      close: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M18 6 6 18M6 6l12 12"/></svg>`,
      flag: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 15s1-1 4-1 5 2 8 2 4-1 4-1V3s-1 1-4 1-5-2-8-2-4 1-4 1z"/><path d="M4 22v-7"/></svg>`,
      download: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><path d="M7 10l5 5 5-5M12 15V3"/></svg>`,
      refresh: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12a9 9 0 1 1-2.64-6.36L21 8"/><path d="M21 3v5h-5"/></svg>`,
      arrowLeft: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M19 12H5M12 19l-7-7 7-7"/></svg>`,
      arrowRight: `<svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M12 5l7 7-7 7"/></svg>`,
    };

    // Logo SVG Line Art Orangutan Minimalis
    const getLogoSVG = (size = 38, colorClass = 'text-forest dark:text-sage', strokeWidth = 2.8) => `
      <svg width="${size}" height="${size}" viewBox="0 0 64 64" fill="none" class="${colorClass} shrink-0" stroke="currentColor" stroke-width="${strokeWidth}" stroke-linecap="round" stroke-linejoin="round" aria-label="Logo SIPINTAR Orangutan">
        <circle cx="13" cy="31" r="5.5"/>
        <circle cx="51" cy="31" r="5.5"/>
        <path d="M18 28c0-10.5 6-16.5 14-16.5S46 17.5 46 28v8c0 10-6 16-14 16s-14-6-14-16v-8z"/>
        <path d="M21.5 31c0-5 4.8-8.5 10.5-8.5s10.5 3.5 10.5 8.5"/>
        <path d="M24 38.5c0-4 3.6-6.5 8-6.5s8 2.5 8 6.5"/>
        <circle cx="25.5" cy="29.5" r="1.9" fill="currentColor" stroke="none"/>
        <circle cx="38.5" cy="29.5" r="1.9" fill="currentColor" stroke="none"/>
        <path d="M27.5 41.5c1.3 1.7 2.8 2.5 4.5 2.5s3.2-.8 4.5-2.5"/>
        <path d="M27.5 15.5c2.2-2.2 6.8-2.2 9 0"/>
      </svg>`;

    const MOTIVATION_QUOTES = [
      'Belajar bukan tentang seberapa cepat kamu selesai, tetapi seberapa jujur dan sungguh-sungguh kamu memahami.',
      'Setiap soal yang kamu kerjakan hari ini adalah langkah kecil menuju masa depan yang lebih besar.',
      'Tetap tenang, tarik napas dalam, dan percaya pada usaha belajarmu sendiri.',
      'Kesalahan hari ini adalah guru terbaik untuk hasil yang lebih baik di ujian berikutnya.',
      'Kecerdasan tumbuh bersama ketelitian dan kejujuran. Teruslah melangkah maju.',
      'Fokus pada kemajuanmu sendiri, bukan membandingkan dirimu dengan orang lain.',
    ];

    // Hash SHA-256 deterministik
    async function hashPassword(plain) {
      try {
        if (window.crypto && window.crypto.subtle) {
          const enc = new TextEncoder().encode(plain + '::SIPINTAR_SALT');
          const buf = await crypto.subtle.digest('SHA-256', enc);
          return Array.from(new Uint8Array(buf)).map(b => b.toString(16).padStart(2, '0')).join('');
        }
      } catch (e) {}
      let h = 5381;
      const str = plain + '::SIPINTAR_SALT';
      for (let i = 0; i < str.length; i++) h = ((h << 5) + h) + str.charCodeAt(i);
      return 'fb_' + (h >>> 0).toString(16);
    }

    function generateAccessCode() {
      const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
      let code = '';
      for (let i = 0; i < 6; i++) code += chars[Math.floor(Math.random() * chars.length)];
      return code;
    }

    function esc(str = '') {
      return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;').replace(/'/g, '&#39;');
    }
    function fmtDate(iso) {
      if (!iso) return '-';
      return new Date(iso).toLocaleDateString('id-ID', { day: '2-digit', month: 'short', year: 'numeric' });
    }
    function fmtDateTime(iso) {
      if (!iso) return '-';
      return new Date(iso).toLocaleString('id-ID', { day: '2-digit', month: 'short', year: 'numeric', hour: '2-digit', minute: '2-digit' });
    }
    function uid(prefix = 'id') { return `${prefix}_${Date.now()}_${Math.random().toString(36).slice(2, 7)}`; }
    function getInitials(name = '') {
      const parts = name.trim().split(/\s+/);
      return ((parts[0]?.[0] || '') + (parts[1]?.[0] || parts[0]?.[1] || '')).toUpperCase();
    }

    const NAMES_9A_32 = [
      'Budi Santoso', 'Siti Aminah', 'Ahmad Fauzi', 'Dewi Lestari', 'Rizky Pratama',
      'Nadia Rahmawati', 'Dimas Saputra', 'Aulia Putri', 'Fajar Nugroho', 'Maya Kusuma',
      'Hendra Wijaya', 'Intan Permata', 'Galih Ramadan', 'Tiara Maharani', 'Yusuf Maulana',
      'Salma Azzahra', 'Bagas Aditya', 'Laila Safitri', 'Kevin Ardiansyah', 'Putri Anggraini',
      'Farhan Hakim', 'Rina Melati', 'Daffa Firmansyah', 'Citra Wulandari', 'Zaki Mubarak',
      'Dina Oktaviani', 'Reza Pahlevi', 'Annisa Zahra', 'Ilham Kurniawan', 'Mega Puspitasari',
      'Bayu Setiawan', 'Tasya Kamila'
    ];

    async function createSeedDB() {
      const guruHash = await hashPassword('guru123');
      const siswaHash = await hashPassword('siswa123');
      const now = Date.now();

      const students9A = NAMES_9A_32.map((name, idx) => {
        const nis = String(102401 + idx);
        return { id: `u_s_${nis}`, userId: nis, passwordHash: siswaHash, role: 'student', name, className: '9A', avatar: getInitials(name) };
      });

      const otherClassNames = {
        '9B': ['Aditya Mahendra', 'Salsa Nabila', 'Raka Pratama'],
        '9C': ['Bintang Ramadhan', 'Kezia Aurelia'],
        '9D': ['Naufal Azka', 'Clara Salsabila'],
        '9E': ['Fikri Haikal', 'Alya Puspita'],
        '9F': ['Reno Wijaya', 'Dinda Kirana'],
        '9G': ['Taufik Hidayat', 'Vina Agustina'],
        '9H': ['Gibran Alfarizi', 'Syahla Putri'],
      };
      let nextNis = 102501;
      const otherStudents = [];
      Object.entries(otherClassNames).forEach(([cls, names]) => {
        names.forEach(name => {
          const nis = String(nextNis++);
          otherStudents.push({ id: `u_s_${nis}`, userId: nis, passwordHash: siswaHash, role: 'student', name, className: cls, avatar: getInitials(name) });
        });
      });

      return {
        settings: { schoolName: 'SMP Negeri Harapan Bangsa', defaultKKM: 75 },
        users: [
          { id: 'u_guru1', userId: 'GURU01', passwordHash: guruHash, role: 'teacher', name: 'Ibu Ratna Sari, S.Pd.', subject: 'Ilmu Pengetahuan Alam', avatar: 'RS' },
          ...students9A,
          ...otherStudents,
        ],
        classes: [...CLASSES_LIST],
        subjects: ['IPA', 'Matematika', 'Bahasa Indonesia', 'Bahasa Inggris', 'IPS'],
        bankQuestions: [
          {
            id: 'bq_1', subject: 'IPA', type: 'pg', weight: 25,
            text: 'Organ pencernaan manusia yang berfungsi menyerap sari-sari makanan secara utama adalah...',
            image: '', options: ['Lambung', 'Usus halus', 'Usus besar', 'Kerongkongan'], correctIndex: 1,
            explanation: 'Usus halus memiliki vili yang memperluas permukaan penyerapan sari-sari makanan.'
          },
          {
            id: 'bq_2', subject: 'IPA', type: 'multi', weight: 25,
            text: 'Manakah yang termasuk enzim yang dihasilkan oleh pankreas? (Pilih lebih dari satu)',
            image: '', options: ['Amilase', 'Tripsin', 'Pepsin', 'Lipase'], correctIndices: [0, 1, 3],
            explanation: 'Pankreas menghasilkan amilase, tripsin, dan lipase.'
          },
          {
            id: 'bq_3', subject: 'IPA', type: 'tf', weight: 20,
            text: 'Usus besar berfungsi utama untuk menyerap kembali air dari sisa-sisa makanan.',
            image: '', correctBool: true, explanation: 'Benar, usus besar mengatur kadar air pada feses.'
          },
          {
            id: 'bq_4', subject: 'IPA', type: 'essay', weight: 30,
            text: 'Jelaskan secara singkat 2 cara menjaga kesehatan sistem pencernaan sehari-hari.',
            image: '', explanation: 'Contoh: makan makanan berserat, minum air putih cukup, makan teratur.'
          },
        ],
        exams: [
          {
            id: 'ex_1', title: 'Ulangan Harian — Sistem Pencernaan', subject: 'IPA', className: '9A',
            teacherName: 'Ibu Ratna Sari, S.Pd.', date: new Date().toISOString().slice(0, 10),
            startTime: '07:30', endTime: '17:00', duration: 30, status: 'berlangsung',
            instructions: 'Baca setiap soal dengan teliti. Jangan berpindah tab atau keluar dari layar penuh selama ujian berlangsung.',
            shuffleQuestions: false, shuffleOptions: false, antiCheatMode: 'autosubmit',
            maxViolations: 3, maxRetakes: 1, publishGrade: true, showAnswers: true, showExplanation: true,
            kkm: 75, accessCode: 'IPA9AX', codeExpiresAt: now + 10 * 60 * 1000,
            questions: [
              { id: 'q_1', type: 'pg', weight: 25, text: 'Organ pencernaan manusia yang berfungsi menyerap sari-sari makanan secara utama adalah...', image: '', options: ['Lambung', 'Usus halus', 'Usus besar', 'Kerongkongan'], correctIndex: 1, explanation: 'Usus halus memiliki vili untuk penyerapan nutrisi.' },
              { id: 'q_2', type: 'multi', weight: 25, text: 'Pilihlah enzim-enzim yang dihasilkan oleh pankreas! (Jawaban lebih dari satu)', image: '', options: ['Amilase', 'Tripsin', 'Pepsin', 'Lipase'], correctIndices: [0, 1, 3], explanation: 'Pankreas menghasilkan Amilase, Tripsin, dan Lipase.' },
              { id: 'q_3', type: 'tf', weight: 20, text: 'Pernyataan: Asam klorida (HCl) di dalam lambung berfungsi membantu membunuh kuman yang masuk bersama makanan.', image: '', correctBool: true, explanation: 'Benar, HCl membunuh kuman dan mengaktifkan pepsinogen.' },
              { id: 'q_4', type: 'essay', weight: 30, text: 'Jelaskan secara singkat 2 cara menjaga kesehatan sistem pencernaan dalam kehidupan sehari-hari!', image: '', explanation: 'Konsumsi serat, minum air putih cukup, makan teratur.' },
            ]
          },
          {
            id: 'ex_2', title: 'Evaluasi Teks Laporan Percobaan', subject: 'Bahasa Indonesia', className: '9A',
            teacherName: 'Ibu Ratna Sari, S.Pd.', date: new Date(now - 6 * 86400000).toISOString().slice(0, 10),
            startTime: '08:00', endTime: '09:00', duration: 40, status: 'selesai',
            instructions: 'Jawablah dengan bahasa Indonesia yang baik dan benar.',
            shuffleQuestions: false, shuffleOptions: false, antiCheatMode: 'warning',
            maxViolations: 3, maxRetakes: 1, publishGrade: true, showAnswers: true, showExplanation: true,
            kkm: 75, accessCode: 'BIN88Z', codeExpiresAt: now + 10 * 60 * 1000,
            questions: [
              { id: 'qb_1', type: 'pg', weight: 100, text: 'Tujuan utama dari teks laporan percobaan adalah...', image: '', options: ['Menghibur pembaca', 'Melaporkan hasil pengamatan secara objektif', 'Membujuk pembeli', 'Menceritakan pengalaman pribadi'], correctIndex: 1, explanation: 'Bersifat objektif dan faktual.' }
            ]
          },
          {
            id: 'ex_3', title: 'Quiz Bilangan Berpangkat & Akar', subject: 'Matematika', className: '9A',
            teacherName: 'Ibu Ratna Sari, S.Pd.', date: new Date(now + 2 * 86400000).toISOString().slice(0, 10),
            startTime: '09:00', endTime: '10:30', duration: 45, status: 'akan_datang',
            instructions: 'Gunakan kertas coret-coret bila diperlukan.',
            shuffleQuestions: true, shuffleOptions: false, antiCheatMode: 'warning',
            maxViolations: 3, maxRetakes: 1, publishGrade: true, showAnswers: false, showExplanation: false,
            kkm: 75, accessCode: 'MTK9B2', codeExpiresAt: now + 10 * 60 * 1000,
            questions: [
              { id: 'qm_1', type: 'pg', weight: 50, text: 'Hasil dari 2³ × 2² adalah...', image: '', options: ['16', '24', '32', '64'], correctIndex: 2, explanation: '2⁵ = 32.' },
              { id: 'qm_2', type: 'tf', weight: 50, text: 'Nilai dari 5⁰ sama dengan 0.', image: '', correctBool: false, explanation: 'Salah, bernilai 1.' },
            ]
          }
        ],
        attempts: [
          { id: 'att_1', examId: 'ex_2', studentUserId: '102401', studentName: 'Budi Santoso', className: '9A', attemptNumber: 1, startedAt: new Date(now - 6 * 86400000).toISOString(), submittedAt: new Date(now - 6 * 86400000 + 18 * 60000).toISOString(), durationUsedSec: 1080, status: 'submitted', score: 82, autoScore: 82, essayGrades: {}, teacherComment: 'Bagus, pertahankan.', answers: { qb_1: 1 }, flagged: {}, violations: 0, violationReason: '' },
          { id: 'att_2', examId: 'ex_1', studentUserId: '102401', studentName: 'Budi Santoso', className: '9A', attemptNumber: 1, startedAt: new Date(now - 3 * 3600000).toISOString(), submittedAt: new Date(now - 2.6 * 3600000).toISOString(), durationUsedSec: 1320, status: 'submitted', score: 90, autoScore: 90, essayGrades: {}, teacherComment: 'Sangat baik, meningkat pesat!', answers: { q_1: 1, q_2: [0, 1, 3], q_3: true, q_4: 'Makan serat dan minum air putih.' }, flagged: {}, violations: 0, violationReason: '' },
          { id: 'att_3', examId: 'ex_2', studentUserId: '102402', studentName: 'Siti Aminah', className: '9A', attemptNumber: 1, startedAt: new Date(now - 6 * 86400000).toISOString(), submittedAt: new Date(now - 6 * 86400000 + 20 * 60000).toISOString(), durationUsedSec: 1200, status: 'submitted', score: 94, autoScore: 94, essayGrades: {}, teacherComment: 'Pemahaman materi sangat kuat.', answers: { qb_1: 1 }, flagged: {}, violations: 0, violationReason: '' },
          { id: 'att_4', examId: 'ex_2', studentUserId: '102403', studentName: 'Ahmad Fauzi', className: '9A', attemptNumber: 1, startedAt: new Date(now - 6 * 86400000).toISOString(), submittedAt: new Date(now - 6 * 86400000 + 25 * 60000).toISOString(), durationUsedSec: 1500, status: 'submitted', score: 66, autoScore: 66, essayGrades: {}, teacherComment: 'Perlu belajar lebih teliti.', answers: { qb_1: 0 }, flagged: {}, violations: 1, violationReason: '' },
        ],
        violations: [
          { id: 'vio_1', examId: 'ex_2', examTitle: 'Evaluasi Teks Laporan Percobaan', studentUserId: '102403', studentName: 'Ahmad Fauzi', className: '9A', activity: 'Berpindah Tab / Meninggalkan Halaman', time: new Date(now - 6 * 86400000 + 12 * 60000).toISOString(), count: 1, submitStatus: 'Dilanjutkan (Peringatan)', confirmed: false }
        ],
        retakeGrants: {},
        activeExamSession: null,
      };
    }

    let DB = null;
    let currentUser = null;
    let currentView = 'beranda';
    let sidebarOpen = false;
    let chartInstances = {};
    let examTimerInterval = null;
    let codeRefreshInterval = null;
    let examAlertFlags = { m10: false, m5: false, m1: false, half: false, left5: false, all: false };
    let codeFailCount = {};
    let examDraft = null;
    let previewingExam = false;
    let selectedDetailExamId = null;
    let resultsTab = 'peringkat';
    let scheduleFilter = 'semua';
    let bankSearch = '';
    let selectedClassManage = null; // null = grid 9A-9H, '9A' = detail kelas
    let quoteIndex = 0;

    async function initDB() {
      const raw = localStorage.getItem(DB_KEY);
      if (raw) {
        try {
          DB = JSON.parse(raw);
          if (!DB.users || !DB.exams || !DB.classes) throw new Error('Invalid');
        } catch (e) {
          DB = await createSeedDB();
          saveDB();
        }
      } else {
        DB = await createSeedDB();
        saveDB();
      }
      if (localStorage.getItem(THEME_KEY) === 'dark') document.documentElement.classList.add('dark');
      const sess = localStorage.getItem(SESSION_KEY);
      if (sess) {
        try {
          const parsed = JSON.parse(sess);
          const found = DB.users.find(u => u.userId === parsed.userId);
          if (found) currentUser = found;
        } catch (e) {}
      }
    }

    function saveDB() { localStorage.setItem(DB_KEY, JSON.stringify(DB)); }

    function toggleDarkMode() {
      const isDark = document.documentElement.classList.toggle('dark');
      localStorage.setItem(THEME_KEY, isDark ? 'dark' : 'light');
      toast(isDark ? 'Mode gelap diaktifkan' : 'Mode terang diaktifkan', 'info');
      setTimeout(() => renderActiveCharts(), 80);
    }

    function toast(msg, type = 'success') {
      const container = document.getElementById('toast-container');
      const styles = {
        success: 'bg-forest text-white border-forest-light',
        info: 'bg-white dark:bg-[#1B2420] text-charcoal dark:text-slate-100 border-sage',
        warn: 'bg-amberaccent text-white border-amber-400',
        danger: 'bg-softred text-white border-red-400',
      };
      const el = document.createElement('div');
      el.className = `pointer-events-auto flex items-center gap-3 px-4 py-3 rounded-2xl border shadow-lg text-xs sm:text-sm font-medium animate-fade-in ${styles[type] || styles.info}`;
      el.innerHTML = `<span class="w-2 h-2 rounded-full bg-current shrink-0"></span><span>${esc(msg)}</span>`;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transform = 'translateX(14px)';
        el.style.transition = 'all 0.25s ease';
        setTimeout(() => el.remove(), 250);
      }, 3400);
    }

    function openModal(html, maxWidth = 'max-w-lg') {
      const root = document.getElementById('modal-root');
      const box = document.getElementById('modal-box');
      box.className = `bg-white dark:bg-[#1B2420] rounded-3xl shadow-2xl border border-slate-200/80 dark:border-white/10 w-full ${maxWidth} max-h-[90vh] overflow-y-auto animate-fade-in`;
      box.innerHTML = html;
      root.classList.remove('hidden');
      root.classList.add('flex');
    }
    function closeModal() {
      const root = document.getElementById('modal-root');
      root.classList.add('hidden');
      root.classList.remove('flex');
    }
    document.getElementById('modal-root').addEventListener('click', (e) => { if (e.target.id === 'modal-root') closeModal(); });

    function refreshExpiredAccessCodes() {
      const now = Date.now();
      let changed = false;
      DB.exams.forEach(ex => {
        if (!ex.codeExpiresAt || now >= ex.codeExpiresAt) {
          ex.accessCode = generateAccessCode();
          ex.codeExpiresAt = now + 10 * 60 * 1000;
          changed = true;
        }
      });
      if (changed) saveDB();
    }

    function regenerateExamCode(examId) {
      const ex = DB.exams.find(e => e.id === examId);
      if (!ex) return;
      ex.accessCode = generateAccessCode();
      ex.codeExpiresAt = Date.now() + 10 * 60 * 1000;
      saveDB();
      toast(`Kode sesi diperbarui: ${ex.accessCode}`, 'success');
      render();
    }

    function copyText(txt, label = 'Kode') {
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(txt).then(() => toast(`${label} disalin: ${txt}`, 'success')).catch(() => fallbackCopy(txt, label));
      } else fallbackCopy(txt, label);
    }
    function fallbackCopy(txt, label) {
      const ta = document.createElement('textarea');
      ta.value = txt; document.body.appendChild(ta); ta.select();
      try { document.execCommand('copy'); toast(`${label} disalin: ${txt}`, 'success'); } catch (e) { toast('Gagal menyalin', 'danger'); }
      ta.remove();
    }

    function getNotSubmittedStudents(exam) {
      if (!exam) return [];
      const classStudents = DB.users.filter(u => u.role === 'student' && u.className === exam.className);
      const submittedIds = new Set(DB.attempts.filter(a => a.examId === exam.id).map(a => a.studentUserId));
      return classStudents.filter(s => !submittedIds.has(s.userId));
    }
    function getSubmittedAttempts(exam) {
      if (!exam) return [];
      return DB.attempts.filter(a => a.examId === exam.id);
    }
    function getStudentProgressStatus(studentUserId) {
      const atts = DB.attempts.filter(a => a.studentUserId === studentUserId).sort((a, b) => new Date(a.submittedAt) - new Date(b.submittedAt));
      if (!atts.length) return { label: 'Belum Ada Nilai', cls: 'bg-slate-100 text-slate-600 dark:bg-white/10 dark:text-slate-300', avg: '-' };
      const avg = Math.round(atts.reduce((s, a) => s + (a.score || 0), 0) / atts.length);
      if (atts.length >= 2) {
        const diff = atts[atts.length - 1].score - atts[atts.length - 2].score;
        if (diff > 0) return { label: `Naik (+${diff})`, cls: 'bg-emerald-100 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300', avg };
        if (diff < 0) return { label: `Perlu Perhatian (${diff})`, cls: 'bg-softred-soft text-softred dark:bg-softred/20', avg };
        return { label: 'Stabil', cls: 'bg-forest-soft text-forest dark:bg-forest/30 dark:text-sage', avg };
      }
      if (avg >= (DB.settings.defaultKKM || 75)) return { label: 'Stabil', cls: 'bg-forest-soft text-forest dark:bg-forest/30 dark:text-sage', avg };
      return { label: 'Perlu Perhatian', cls: 'bg-amberaccent-soft text-amber-800 dark:bg-amberaccent/20 dark:text-amber-300', avg };
    }

    function calculateAttemptScore(exam, answers, essayGrades = {}) {
      let totalWeight = 0, earned = 0;
      exam.questions.forEach(q => {
        const w = Number(q.weight || 0);
        totalWeight += w;
        const ans = answers[q.id];
        if (q.type === 'pg' && ans === q.correctIndex) earned += w;
        else if (q.type === 'tf' && ans === q.correctBool) earned += w;
        else if (q.type === 'multi') {
          const correctSet = new Set(q.correctIndices || []);
          const ansArr = Array.isArray(ans) ? ans : [];
          if (correctSet.size > 0 && ansArr.length > 0) {
            let r = 0, wr = 0;
            ansArr.forEach(i => { if (correctSet.has(i)) r++; else wr++; });
            earned += w * Math.max(0, (r - wr * 0.5) / correctSet.size);
          }
        } else if (q.type === 'essay' && essayGrades && typeof essayGrades[q.id] === 'number') {
          earned += Math.min(w, Math.max(0, essayGrades[q.id]));
        }
      });
      return totalWeight <= 0 ? 0 : Math.round((earned / totalWeight) * 100);
    }

    function destroyCharts() {
      Object.values(chartInstances).forEach(c => { try { c.destroy(); } catch (e) {} });
      chartInstances = {};
    }

    function render() {
      destroyCharts();
      refreshExpiredAccessCodes();
      const app = document.getElementById('app');

      if (!currentUser) {
        stopExamMonitoring();
        app.innerHTML = renderLoginPage();
        bindLoginEvents();
        return;
      }

      if (currentUser.role === 'student' && DB.activeExamSession && DB.activeExamSession.studentUserId === currentUser.userId) {
        app.innerHTML = renderExamTakingPage();
        startExamTimerLoop();
        startExamMonitoring();
        return;
      } else {
        stopExamMonitoring();
      }

      if (currentUser.role === 'teacher') {
        app.innerHTML = renderTeacherLayout();
        setTimeout(() => renderActiveCharts(), 50);
      } else {
        app.innerHTML = renderStudentLayout();
        setTimeout(() => renderActiveCharts(), 50);
      }
    }

    /* =====================================================================
       1. HALAMAN LOGIN ULTRA-SIMPEL (HANYA LOGO BESAR, TAGLINE, FORM)
       ===================================================================== */
    function renderLoginPage() {
      return `
      <div class="min-h-screen flex flex-col items-center justify-center relative overflow-hidden px-4 py-10">
        <div class="pointer-events-none absolute -top-28 -left-28 w-96 h-96 rounded-full bg-sage/30 dark:bg-forest/20 blur-3xl"></div>
        <div class="pointer-events-none absolute -bottom-28 -right-28 w-96 h-96 rounded-full bg-amberaccent/15 dark:bg-sage/10 blur-3xl"></div>

        <button onclick="toggleDarkMode()" class="btn-fx fixed top-5 right-5 z-20 p-2.5 rounded-2xl bg-white/85 dark:bg-[#1B2420]/85 border border-slate-200/80 dark:border-white/10 text-charcoal dark:text-slate-200 shadow-card" title="Ubah Tema">
          ${document.documentElement.classList.contains('dark') ? ICONS.sun : ICONS.moon}
        </button>

        <div class="w-full max-w-sm relative z-10 flex flex-col items-center text-center animate-fade-in">
          <!-- Logo Orangutan Besar & Elegan -->
          <div class="mb-5">
            ${getLogoSVG(128, 'text-forest dark:text-sage', 2.4)}
          </div>
          <div class="font-extrabold tracking-[0.14em] text-forest dark:text-sage text-xl mb-1.5">SIPINTAR</div>
          <h1 class="text-lg sm:text-xl font-bold text-charcoal dark:text-white tracking-tight mb-8">
            Belajar Cerdas, Ujian Berkualitas.
          </h1>

          <!-- Form Masuk Sederhana -->
          <div class="w-full bg-white/90 dark:bg-[#1B2420]/90 backdrop-blur-md rounded-3xl border border-slate-200/80 dark:border-white/10 shadow-soft p-6 sm:p-7 text-left">
            <div id="login-error" class="hidden mb-4 px-4 py-3 rounded-2xl bg-softred-soft dark:bg-softred/15 border border-softred/30 text-softred text-xs font-medium"></div>
            <form id="login-form" class="space-y-4">
              <div>
                <label class="block text-xs font-bold text-charcoal dark:text-slate-200 mb-1.5">NIS / ID Pengguna</label>
                <input id="login-userid" type="text" required autocomplete="username" placeholder="Masukkan NIS atau ID Pengguna"
                  class="w-full px-4 py-3 rounded-2xl bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 focus:border-forest focus:ring-2 focus:ring-forest/20 outline-none text-sm transition" />
              </div>
              <div>
                <label class="block text-xs font-bold text-charcoal dark:text-slate-200 mb-1.5">KODE / Password</label>
                <div class="relative">
                  <input id="login-password" type="password" required autocomplete="current-password" placeholder="Masukkan password"
                    class="w-full px-4 py-3 pr-16 rounded-2xl bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 focus:border-forest focus:ring-2 focus:ring-forest/20 outline-none text-sm transition" />
                  <button type="button" onclick="const i=document.getElementById('login-password');i.type=i.type==='password'?'text':'password';this.textContent=i.type==='password'?'Lihat':'Tutup';" class="btn-fx absolute right-3 top-1/2 -translate-y-1/2 text-xs font-bold text-forest dark:text-sage px-2 py-1 rounded-lg hover:bg-forest-soft dark:hover:bg-white/10">
                    Lihat
                  </button>
                </div>
              </div>
              <button type="submit" class="btn-fx w-full py-3.5 rounded-2xl bg-forest hover:bg-forest-light text-white font-extrabold text-sm tracking-wide shadow-lg shadow-forest/20 mt-1">
                MASUK
              </button>
            </form>
          </div>
        </div>
      </div>`;
    }

    function bindLoginEvents() {
      const form = document.getElementById('login-form');
      if (!form) return;
      form.addEventListener('submit', async (e) => {
        e.preventDefault();
        const userId = document.getElementById('login-userid').value.trim().toUpperCase();
        const pass = document.getElementById('login-password').value;
        const errBox = document.getElementById('login-error');
        const user = DB.users.find(u => u.userId.toUpperCase() === userId);
        const hashed = await hashPassword(pass);

        if (!user || user.passwordHash !== hashed) {
          errBox.textContent = 'NIS / ID Pengguna atau password tidak sesuai.';
          errBox.classList.remove('hidden');
          return;
        }
        errBox.classList.add('hidden');
        currentUser = user;
        currentView = 'beranda';
        selectedClassManage = null;
        localStorage.setItem(SESSION_KEY, JSON.stringify({ userId: user.userId }));
        toast(`Selamat datang, ${user.name}`, 'success');
        render();
      });
    }

    function logout() {
      currentUser = null;
      localStorage.removeItem(SESSION_KEY);
      sidebarOpen = false;
      toast('Anda telah keluar dari SIPINTAR.', 'info');
      render();
    }

    function navigate(view) {
      currentView = view;
      sidebarOpen = false;
      previewingExam = false;
      if (view === 'buat_ujian' && !examDraft) resetExamDraft();
      render();
    }

    /* =====================================================================
       2. LAYOUT DASHBOARD GURU
       ===================================================================== */
    function renderTeacherLayout() {
      const navItems = [
        { id: 'beranda', label: 'Beranda', icon: ICONS.home },
        { id: 'jadwal', label: 'Jadwal Ulangan', icon: ICONS.calendar },
        { id: 'buat_ujian', label: 'Buat Ujian', icon: ICONS.edit },
        { id: 'bank_soal', label: 'Bank Soal', icon: ICONS.book },
        { id: 'hasil', label: 'Hasil Ujian', icon: ICONS.award },
        { id: 'analisis', label: 'Analisis Siswa', icon: ICONS.chart },
        { id: 'pelanggaran', label: 'Riwayat Pelanggaran', icon: ICONS.shield },
        { id: 'pengaturan', label: 'Pengaturan', icon: ICONS.settings },
      ];

      let content = '';
      if (currentView === 'beranda') content = renderTeacherHome();
      else if (currentView === 'jadwal') content = renderTeacherSchedule();
      else if (currentView === 'buat_ujian') content = renderTeacherExamBuilder();
      else if (currentView === 'bank_soal') content = renderTeacherBankSoal();
      else if (currentView === 'hasil') content = renderTeacherResults();
      else if (currentView === 'analisis') content = renderTeacherAnalytics();
      else if (currentView === 'pelanggaran') content = renderTeacherViolations();
      else if (currentView === 'pengaturan') content = renderTeacherSettings();

      return `
      <div class="min-h-screen flex bg-warm dark:bg-warm-dark">
        ${sidebarOpen ? `<div onclick="sidebarOpen=false;render()" class="fixed inset-0 bg-black/40 z-30 lg:hidden"></div>` : ''}

        <aside class="fixed lg:sticky top-0 left-0 z-40 h-screen w-64 bg-white dark:bg-[#17201C] border-r border-slate-200/70 dark:border-white/10 flex flex-col transition-transform duration-300 ${sidebarOpen ? 'translate-x-0' : '-translate-x-full lg:translate-x-0'}">
          <div class="p-5 flex items-center gap-3 border-b border-slate-100 dark:border-white/10">
            ${getLogoSVG(38, 'text-forest dark:text-sage', 3)}
            <div>
              <div class="font-extrabold text-forest dark:text-sage tracking-tight leading-none text-lg">SIPINTAR</div>
              <div class="text-[10px] font-semibold text-charcoal-muted dark:text-slate-400 mt-1">Portal Guru</div>
            </div>
          </div>
          <nav class="flex-1 p-3 space-y-1 overflow-y-auto">
            ${navItems.map(item => {
              const active = currentView === item.id;
              return `
              <button onclick="navigate('${item.id}')" class="btn-fx w-full flex items-center gap-3 px-3.5 py-2.5 rounded-2xl text-sm font-semibold ${active ? 'bg-forest text-white shadow-md shadow-forest/20' : 'text-charcoal-muted dark:text-slate-300 hover:bg-forest-soft/70 dark:hover:bg-white/5 hover:text-forest dark:hover:text-sage'}">
                ${item.icon}<span>${item.label}</span>
              </button>`;
            }).join('')}
          </nav>
          <div class="p-4 border-t border-slate-100 dark:border-white/10 space-y-2.5">
            <div class="flex items-center gap-3 px-2">
              <div class="w-9 h-9 rounded-full bg-forest-soft dark:bg-forest/30 text-forest dark:text-sage font-bold text-xs flex items-center justify-center shrink-0">${esc(currentUser.avatar)}</div>
              <div class="min-w-0">
                <div class="text-xs font-bold truncate">${esc(currentUser.name)}</div>
                <div class="text-[10px] text-charcoal-muted dark:text-slate-400">${esc(currentUser.userId)}</div>
              </div>
            </div>
            <div class="flex gap-2">
              <button onclick="toggleDarkMode()" class="btn-fx flex-1 py-2 rounded-xl bg-warm dark:bg-white/5 text-xs font-semibold flex items-center justify-center gap-1.5">
                ${document.documentElement.classList.contains('dark') ? ICONS.sun + ' Terang' : ICONS.moon + ' Gelap'}
              </button>
              <button onclick="logout()" class="btn-fx flex-1 py-2 rounded-xl bg-softred-soft dark:bg-softred/15 text-softred text-xs font-bold flex items-center justify-center gap-1.5">
                ${ICONS.logout} Keluar
              </button>
            </div>
          </div>
        </aside>

        <div class="flex-1 min-w-0 flex flex-col">
          <header class="sticky top-0 z-20 bg-white/85 dark:bg-[#17201C]/85 backdrop-blur-md border-b border-slate-200/60 dark:border-white/10 px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-4">
            <div class="flex items-center gap-3">
              <button onclick="sidebarOpen=true;render()" class="btn-fx lg:hidden p-2 rounded-xl bg-warm dark:bg-white/5">${ICONS.menu}</button>
              <h1 class="text-base sm:text-lg font-extrabold tracking-tight truncate">${navItems.find(n => n.id === currentView)?.label || 'Beranda'}</h1>
            </div>
            <div class="flex items-center gap-2.5">
              <button onclick="selectedClassManage=null;navigate('pengaturan')" class="btn-fx hidden sm:inline-flex items-center gap-1.5 px-3.5 py-2 rounded-2xl bg-forest-soft dark:bg-forest/25 text-forest dark:text-sage text-xs font-bold">
                ${ICONS.users} Kelola Kelas 9A–9H
              </button>
              <button onclick="resetExamDraft();navigate('buat_ujian')" class="btn-fx inline-flex items-center gap-1.5 px-4 py-2 rounded-2xl bg-forest hover:bg-forest-light text-white text-xs font-bold shadow-sm">
                ${ICONS.plus} Buat Ujian
              </button>
            </div>
          </header>
          <main class="flex-1 p-4 sm:p-6 lg:p-8 max-w-7xl w-full mx-auto animate-fade-in">
            ${content}
          </main>
        </div>
      </div>`;
    }

    // A. Beranda Guru (Kartu Statistik Bisa Diklik)
    function renderTeacherHome() {
      const students = DB.users.filter(u => u.role === 'student');
      const activeExam = DB.exams.find(e => e.status === 'berlangsung') || DB.exams[0];
      const submittedAtts = getSubmittedAttempts(activeExam);
      const notDoneList = getNotSubmittedStudents(activeExam);
      const avgScore = DB.attempts.length ? Math.round(DB.attempts.reduce((a, b) => a + (b.score || 0), 0) / DB.attempts.length) : 0;

      return `
      <div class="space-y-6">
        <div class="bg-gradient-to-r from-forest to-forest-light rounded-3xl p-6 sm:p-7 text-white shadow-soft flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
          <div>
            <p class="text-sage-light text-xs font-semibold uppercase tracking-wider mb-1">${esc(DB.settings.schoolName)}</p>
            <h2 class="text-xl sm:text-2xl font-extrabold">Selamat datang, ${esc(currentUser.name)}</h2>
            <p class="text-sm text-white/80 mt-1">Klik kartu statistik di bawah untuk melihat rincian siswa, jadwal, maupun status pengerjaan ujian secara langsung.</p>
          </div>
          <div class="hidden sm:flex bg-white/10 p-3.5 rounded-2xl backdrop-blur-sm">${getLogoSVG(54, 'text-white', 2.6)}</div>
        </div>

        <!-- 5 Kartu Statistik Interaktif -->
        <div class="grid grid-cols-2 lg:grid-cols-5 gap-4">
          <button onclick="openStatModal('students')" class="card-fx btn-fx text-left bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-slate-200/70 dark:border-white/10 shadow-card">
            <div class="w-10 h-10 rounded-2xl bg-forest-soft dark:bg-forest/25 text-forest dark:text-sage flex items-center justify-center mb-3">${ICONS.users}</div>
            <div class="text-2xl font-extrabold">${students.length}</div>
            <div class="text-xs font-semibold text-charcoal-muted dark:text-slate-400 mt-0.5">Total Siswa</div>
            <div class="text-[10px] font-bold text-forest dark:text-sage mt-2">Lihat daftar →</div>
          </button>

          <button onclick="openStatModal('exams')" class="card-fx btn-fx text-left bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-slate-200/70 dark:border-white/10 shadow-card">
            <div class="w-10 h-10 rounded-2xl bg-sage-light/70 dark:bg-white/10 text-forest dark:text-sage flex items-center justify-center mb-3">${ICONS.calendar}</div>
            <div class="text-2xl font-extrabold">${DB.exams.length}</div>
            <div class="text-xs font-semibold text-charcoal-muted dark:text-slate-400 mt-0.5">Total Ujian</div>
            <div class="text-[10px] font-bold text-forest dark:text-sage mt-2">Lihat daftar →</div>
          </button>

          <button onclick="openStatModal('done')" class="card-fx btn-fx text-left bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-slate-200/70 dark:border-white/10 shadow-card">
            <div class="w-10 h-10 rounded-2xl bg-emerald-50 dark:bg-emerald-900/25 text-emerald-700 dark:text-emerald-300 flex items-center justify-center mb-3">${ICONS.check}</div>
            <div class="text-2xl font-extrabold">${submittedAtts.length}</div>
            <div class="text-xs font-semibold text-charcoal-muted dark:text-slate-400 mt-0.5">Sudah Mengerjakan</div>
            <div class="text-[10px] font-bold text-emerald-700 dark:text-emerald-300 mt-2">Klik untuk detail →</div>
          </button>

          <button onclick="openStatModal('notdone')" class="card-fx btn-fx text-left bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-slate-200/70 dark:border-white/10 shadow-card">
            <div class="w-10 h-10 rounded-2xl bg-softred-soft dark:bg-softred/20 text-softred flex items-center justify-center mb-3">${ICONS.clock}</div>
            <div class="text-2xl font-extrabold">${notDoneList.length}</div>
            <div class="text-xs font-semibold text-charcoal-muted dark:text-slate-400 mt-0.5">Belum Mengerjakan</div>
            <div class="text-[10px] font-bold text-softred mt-2">Klik untuk detail →</div>
          </button>

          <button onclick="navigate('analisis')" class="card-fx btn-fx col-span-2 lg:col-span-1 text-left bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-slate-200/70 dark:border-white/10 shadow-card">
            <div class="w-10 h-10 rounded-2xl bg-amberaccent-soft dark:bg-amberaccent/20 text-amber-800 dark:text-amber-300 flex items-center justify-center mb-3">${ICONS.chart}</div>
            <div class="text-2xl font-extrabold">${avgScore}</div>
            <div class="text-xs font-semibold text-charcoal-muted dark:text-slate-400 mt-0.5">Rata-rata Nilai</div>
            <div class="text-[10px] font-bold text-amber-700 dark:text-amber-300 mt-2">Buka analisis →</div>
          </button>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <div class="lg:col-span-7 bg-white dark:bg-[#1B2420] rounded-3xl p-5 sm:p-6 border border-slate-200/70 dark:border-white/10 shadow-card">
            <div class="flex items-center justify-between mb-4">
              <div>
                <h3 class="font-bold text-base">Grafik Perkembangan Nilai Siswa</h3>
                <p class="text-xs text-charcoal-muted dark:text-slate-400">Ringkasan rata-rata nilai dari seluruh ujian tersimpan</p>
              </div>
              <button onclick="navigate('analisis')" class="text-xs font-bold text-forest dark:text-sage hover:underline">Detail →</button>
            </div>
            <div class="h-64 relative"><canvas id="teacherTrendChart"></canvas></div>
          </div>

          <div class="lg:col-span-5 bg-white dark:bg-[#1B2420] rounded-3xl p-5 sm:p-6 border border-slate-200/70 dark:border-white/10 shadow-card space-y-3">
            <div class="flex items-center justify-between">
              <h3 class="font-bold text-base">Ujian Aktif & Kode Sesi</h3>
              <button onclick="navigate('jadwal')" class="text-xs font-bold text-forest dark:text-sage hover:underline">Semua</button>
            </div>
            ${DB.exams.filter(e => e.status === 'berlangsung').map(ex => {
              const remainSec = Math.max(0, Math.floor((ex.codeExpiresAt - Date.now()) / 1000));
              const mm = String(Math.floor(remainSec / 60)).padStart(2, '0');
              const ss = String(remainSec % 60).padStart(2, '0');
              return `
              <div class="p-4 rounded-2xl bg-warm dark:bg-white/5 border border-sage/40 dark:border-white/10 space-y-3">
                <div>
                  <span class="inline-block px-2.5 py-0.5 rounded-full bg-emerald-100 dark:bg-emerald-900/40 text-emerald-700 dark:text-emerald-300 text-[10px] font-bold mb-1">Berlangsung</span>
                  <div class="font-bold text-sm">${esc(ex.title)}</div>
                  <div class="text-xs text-charcoal-muted mt-0.5">${esc(ex.subject)} • Kelas ${esc(ex.className)}</div>
                </div>
                <div class="flex items-center justify-between gap-2 bg-white dark:bg-[#17201C] px-3.5 py-2.5 rounded-xl border border-slate-200/70 dark:border-white/10">
                  <div>
                    <div class="text-[10px] text-charcoal-muted uppercase font-semibold">Kode Sesi</div>
                    <div class="font-extrabold tracking-[0.22em] text-forest dark:text-sage text-lg">${esc(ex.accessCode)}</div>
                  </div>
                  <div class="text-right">
                    <div class="text-[10px] text-amber-700 dark:text-amber-300 font-semibold">${mm}:${ss}</div>
                    <div class="flex gap-1.5 mt-1">
                      <button onclick="copyText('${esc(ex.accessCode)}','Kode sesi')" class="btn-fx px-2.5 py-1 rounded-lg bg-forest-soft dark:bg-forest/30 text-forest dark:text-sage text-[10px] font-bold">Salin</button>
                      <button onclick="showCodeFullscreen('${ex.id}')" class="btn-fx px-2.5 py-1 rounded-lg bg-forest text-white text-[10px] font-bold">Layar</button>
                    </div>
                  </div>
                </div>
              </div>`;
            }).join('') || `<div class="text-center py-8 text-sm text-charcoal-muted">Tidak ada ujian aktif saat ini.</div>`}
          </div>
        </div>
      </div>`;
    }

    // Modal Interaktif saat Kartu Statistik Guru Diklik
    function openStatModal(kind, examFilterId = '') {
      const targetExam = DB.exams.find(e => e.id === examFilterId) || DB.exams.find(e => e.status === 'berlangsung') || DB.exams[0];

      if (kind === 'students') {
        const list = DB.users.filter(u => u.role === 'student');
        openModal(`
          <div class="p-6 space-y-4">
            <div class="flex items-center justify-between">
              <h3 class="font-extrabold text-base">Daftar Seluruh Siswa (${list.length})</h3>
              <button onclick="closeModal()" class="p-1.5 rounded-xl hover:bg-warm dark:hover:bg-white/10">${ICONS.close}</button>
            </div>
            <div class="space-y-2 max-h-[55vh] overflow-y-auto pr-1">
              ${list.map(s => `
                <div class="flex items-center justify-between px-3.5 py-2.5 rounded-2xl bg-warm dark:bg-white/5 text-xs">
                  <div><div class="font-bold">${esc(s.name)}</div><div class="text-charcoal-muted">NIS ${esc(s.userId)}</div></div>
                  <span class="px-2.5 py-1 rounded-full bg-forest-soft dark:bg-forest/30 text-forest dark:text-sage font-bold">Kelas ${esc(s.className)}</span>
                </div>`).join('')}
            </div>
          </div>`, 'max-w-xl');
      } else if (kind === 'exams') {
        openModal(`
          <div class="p-6 space-y-4">
            <div class="flex items-center justify-between">
              <h3 class="font-extrabold text-base">Daftar Ujian (${DB.exams.length})</h3>
              <button onclick="closeModal()" class="p-1.5 rounded-xl hover:bg-warm dark:hover:bg-white/10">${ICONS.close}</button>
            </div>
            <div class="space-y-2.5 max-h-[55vh] overflow-y-auto pr-1">
              ${DB.exams.map(e => `
                <div class="p-3.5 rounded-2xl bg-warm dark:bg-white/5 flex items-center justify-between gap-3 text-xs">
                  <div><div class="font-bold">${esc(e.title)}</div><div class="text-charcoal-muted">${esc(e.subject)} • Kelas ${esc(e.className)} • ${e.questions.length} Soal</div></div>
                  <span class="px-2.5 py-1 rounded-full bg-forest-soft text-forest font-bold capitalize">${e.status.replace('_', ' ')}</span>
                </div>`).join('')}
            </div>
          </div>`, 'max-w-xl');
      } else if (kind === 'done') {
        const atts = getSubmittedAttempts(targetExam).sort((a, b) => (b.score || 0) - (a.score || 0));
        openModal(`
          <div class="p-6 space-y-4">
            <div class="flex items-center justify-between">
              <h3 class="font-extrabold text-base">Sudah Mengerjakan (${atts.length})</h3>
              <button onclick="closeModal()" class="p-1.5 rounded-xl hover:bg-warm dark:hover:bg-white/10">${ICONS.close}</button>
            </div>
            <select onchange="openStatModal('done', this.value)" class="w-full px-3.5 py-2.5 rounded-2xl bg-warm dark:bg-white/5 border border-slate-200 dark:border-white/10 text-xs font-bold outline-none">
              ${DB.exams.map(e => `<option value="${e.id}" ${targetExam?.id === e.id ? 'selected' : ''}>${esc(e.title)} (${e.className})</option>`).join('')}
            </select>
            <div class="space-y-2 max-h-[50vh] overflow-y-auto pr-1">
              ${atts.map(a => `
                <div class="flex items-center justify-between px-3.5 py-2.5 rounded-2xl bg-warm dark:bg-white/5 text-xs">
                  <div><div class="font-bold">${esc(a.studentName)}</div><div class="text-charcoal-muted">NIS ${esc(a.studentUserId)} • Kelas ${esc(a.className)}</div></div>
                  <span class="px-3 py-1 rounded-full bg-emerald-100 text-emerald-700 font-extrabold">Nilai ${a.score}</span>
                </div>`).join('') || `<p class="text-center py-6 text-xs text-charcoal-muted">Belum ada siswa yang mengumpulkan ujian ini.</p>`}
            </div>
          </div>`, 'max-w-xl');
      } else if (kind === 'notdone') {
        const list = getNotSubmittedStudents(targetExam);
        openModal(`
          <div class="p-6 space-y-4">
            <div class="flex items-center justify-between">
              <h3 class="font-extrabold text-base text-softred">Belum Mengerjakan (${list.length})</h3>
              <button onclick="closeModal()" class="p-1.5 rounded-xl hover:bg-warm dark:hover:bg-white/10">${ICONS.close}</button>
            </div>
            <select onchange="openStatModal('notdone', this.value)" class="w-full px-3.5 py-2.5 rounded-2xl bg-warm dark:bg-white/5 border border-slate-200 dark:border-white/10 text-xs font-bold outline-none">
              ${DB.exams.map(e => `<option value="${e.id}" ${targetExam?.id === e.id ? 'selected' : ''}>${esc(e.title)} (${e.className})</option>`).join('')}
            </select>
            <div class="space-y-2 max-h-[50vh] overflow-y-auto pr-1">
              ${list.map(s => `
                <div class="flex items-center justify-between px-3.5 py-2.5 rounded-2xl bg-warm dark:bg-white/5 text-xs">
                  <div><div class="font-bold">${esc(s.name)}</div><div class="text-charcoal-muted">NIS ${esc(s.userId)} • Kelas ${esc(s.className)}</div></div>
                  <span class="px-2.5 py-1 rounded-full bg-amberaccent-soft text-amber-800 font-bold">Menunggu</span>
                </div>`).join('') || `<p class="text-center py-6 text-xs font-semibold text-emerald-600">Seluruh siswa pada kelas ini sudah mengumpulkan ujian.</p>`}
            </div>
          </div>`, 'max-w-xl');
      }
    }

    function showCodeFullscreen(examId) {
      const ex = DB.exams.find(e => e.id === examId);
      if (!ex) return;
      const remainSec = Math.max(0, Math.floor((ex.codeExpiresAt - Date.now()) / 1000));
      const mm = String(Math.floor(remainSec / 60)).padStart(2, '0');
      const ss = String(remainSec % 60).padStart(2, '0');
      openModal(`
        <div class="p-8 text-center space-y-5">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-forest-soft text-forest text-xs font-bold">${getLogoSVG(20)} Kode Sesi Kelas</div>
          <div><h3 class="text-lg font-extrabold">${esc(ex.title)}</h3><p class="text-xs text-charcoal-muted mt-1">${esc(ex.subject)} • Kelas ${esc(ex.className)} • ${ex.duration} menit</p></div>
          <div class="py-7 px-4 rounded-3xl bg-warm dark:bg-black/30 border-2 border-dashed border-forest/40">
            <div class="text-5xl sm:text-6xl font-extrabold tracking-[0.28em] text-forest dark:text-sage select-all">${esc(ex.accessCode)}</div>
          </div>
          <p class="text-xs text-charcoal-muted">Berubah otomatis setiap 10 menit (tersisa sekitar <b>${mm}:${ss}</b>).</p>
          <div class="flex justify-center gap-3">
            <button onclick="copyText('${esc(ex.accessCode)}','Kode sesi')" class="btn-fx px-5 py-2.5 rounded-2xl bg-forest text-white text-sm font-bold">Salin Kode</button>
            <button onclick="regenerateExamCode('${ex.id}');closeModal();" class="btn-fx px-5 py-2.5 rounded-2xl bg-amberaccent-soft text-amber-900 text-sm font-bold">Acak Ulang</button>
            <button onclick="closeModal()" class="btn-fx px-5 py-2.5 rounded-2xl bg-slate-100 dark:bg-white/10 text-sm font-bold">Tutup</button>
          </div>
        </div>`, 'max-w-xl');
    }

    // B. Jadwal Ulangan (Tanpa Emoji)
    function renderTeacherSchedule() {
      const list = DB.exams.filter(e => scheduleFilter === 'semua' ? true : e.status === scheduleFilter);
      const statusBadge = {
        akan_datang: '<span class="px-2.5 py-1 rounded-full bg-amberaccent-soft dark:bg-amberaccent/20 text-amber-800 dark:text-amber-300 text-[11px] font-bold">Akan Datang</span>',
        berlangsung: '<span class="px-2.5 py-1 rounded-full bg-emerald-100 dark:bg-emerald-900/40 text-emerald-700 dark:text-emerald-300 text-[11px] font-bold">Sedang Berlangsung</span>',
        selesai: '<span class="px-2.5 py-1 rounded-full bg-slate-100 dark:bg-white/10 text-slate-600 dark:text-slate-300 text-[11px] font-bold">Selesai</span>',
        ditutup: '<span class="px-2.5 py-1 rounded-full bg-softred-soft dark:bg-softred/20 text-softred text-[11px] font-bold">Ditutup</span>',
      };

      return `
      <div class="space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div class="flex flex-wrap gap-2">
            ${[['semua','Semua'],['akan_datang','Akan Datang'],['berlangsung','Berlangsung'],['selesai','Selesai'],['ditutup','Ditutup']].map(([k, l]) => `
              <button onclick="scheduleFilter='${k}';render()" class="btn-fx px-4 py-2 rounded-2xl text-xs font-bold ${scheduleFilter === k ? 'bg-forest text-white' : 'bg-white dark:bg-[#1B2420] border border-slate-200 dark:border-white/10 text-charcoal-muted'}">${l}</button>`).join('')}
          </div>
          <button onclick="resetExamDraft();navigate('buat_ujian')" class="btn-fx inline-flex items-center gap-1.5 px-4 py-2 rounded-2xl bg-forest text-white text-xs font-bold">${ICONS.plus} Tambah Jadwal</button>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          ${list.map(ex => {
            const remainSec = Math.max(0, Math.floor((ex.codeExpiresAt - Date.now()) / 1000));
            const mm = String(Math.floor(remainSec / 60)).padStart(2, '0');
            const ss = String(remainSec % 60).padStart(2, '0');
            return `
            <div class="card-fx bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-slate-200/70 dark:border-white/10 shadow-card flex flex-col gap-4">
              <div class="flex items-start justify-between gap-3">
                <div>
                  ${statusBadge[ex.status] || ''}
                  <h3 class="font-extrabold text-base mt-2">${esc(ex.title)}</h3>
                  <p class="text-xs text-charcoal-muted mt-1">${esc(ex.subject)} • Kelas ${esc(ex.className)} • ${ex.questions.length} Soal</p>
                </div>
                <select onchange="updateExamStatus('${ex.id}', this.value)" class="text-xs font-semibold px-2.5 py-1.5 rounded-xl bg-warm dark:bg-white/5 border border-slate-200 dark:border-white/10 outline-none">
                  <option value="akan_datang" ${ex.status === 'akan_datang' ? 'selected' : ''}>Akan datang</option>
                  <option value="berlangsung" ${ex.status === 'berlangsung' ? 'selected' : ''}>Berlangsung</option>
                  <option value="selesai" ${ex.status === 'selesai' ? 'selected' : ''}>Selesai</option>
                  <option value="ditutup" ${ex.status === 'ditutup' ? 'selected' : ''}>Ditutup</option>
                </select>
              </div>
              <div class="grid grid-cols-3 gap-2 text-center bg-warm dark:bg-white/5 p-3 rounded-2xl text-xs">
                <div><div class="text-[10px] text-charcoal-muted">Tanggal</div><div class="font-bold mt-0.5">${fmtDate(ex.date)}</div></div>
                <div><div class="text-[10px] text-charcoal-muted">Waktu</div><div class="font-bold mt-0.5">${esc(ex.startTime)}–${esc(ex.endTime)}</div></div>
                <div><div class="text-[10px] text-charcoal-muted">Durasi</div><div class="font-bold mt-0.5">${ex.duration} mnt</div></div>
              </div>
              <div class="flex items-center justify-between gap-2 px-3.5 py-2.5 rounded-2xl bg-forest-soft/70 dark:bg-forest/20 border border-sage/40">
                <div>
                  <div class="text-[10px] font-bold text-forest dark:text-sage uppercase">Kode Sesi (10 mnt)</div>
                  <div class="font-extrabold tracking-[0.2em] text-forest dark:text-sage text-lg">${esc(ex.accessCode)} <span class="text-[10px] font-semibold tracking-normal">(${mm}:${ss})</span></div>
                </div>
                <div class="flex gap-1.5">
                  <button onclick="copyText('${esc(ex.accessCode)}','Kode sesi')" class="btn-fx px-2.5 py-1.5 rounded-xl bg-white dark:bg-[#1B2420] text-forest dark:text-sage text-xs font-bold">Salin</button>
                  <button onclick="showCodeFullscreen('${ex.id}')" class="btn-fx px-2.5 py-1.5 rounded-xl bg-forest text-white text-xs font-bold">Layar</button>
                  <button onclick="regenerateExamCode('${ex.id}')" class="btn-fx p-1.5 rounded-xl bg-amberaccent text-white" title="Acak ulang">${ICONS.refresh}</button>
                </div>
              </div>
              <div class="flex flex-wrap gap-2">
                <button onclick="editExistingExam('${ex.id}')" class="btn-fx flex-1 py-2 rounded-xl bg-warm dark:bg-white/5 text-xs font-bold">Edit</button>
                <button onclick="selectedDetailExamId='${ex.id}';resultsTab='peringkat';navigate('hasil')" class="btn-fx flex-1 py-2 rounded-xl bg-warm dark:bg-white/5 text-xs font-bold">Hasil</button>
                <button onclick="confirmDeleteExam('${ex.id}')" class="btn-fx px-3 py-2 rounded-xl bg-softred-soft text-softred text-xs font-bold">Hapus</button>
              </div>
            </div>`;
          }).join('')}
        </div>
      </div>`;
    }

    function updateExamStatus(id, status) {
      const ex = DB.exams.find(e => e.id === id);
      if (!ex) return;
      ex.status = status; saveDB(); toast(`Status ujian diperbarui.`, 'success'); render();
    }
    function confirmDeleteExam(id) {
      const ex = DB.exams.find(e => e.id === id);
      if (!ex) return;
      openModal(`
        <div class="p-6 text-center space-y-4">
          <div class="w-12 h-12 rounded-2xl bg-softred-soft text-softred flex items-center justify-center mx-auto">${ICONS.trash}</div>
          <h3 class="font-extrabold text-lg">Hapus Ujian?</h3>
          <p class="text-xs text-charcoal-muted">Ujian <b>${esc(ex.title)}</b> akan dihapus permanen.</p>
          <div class="flex gap-3 justify-center pt-2">
            <button onclick="closeModal()" class="btn-fx px-5 py-2.5 rounded-2xl bg-slate-100 dark:bg-white/10 text-xs font-bold">Batal</button>
            <button onclick="DB.exams=DB.exams.filter(e=>e.id!=='${id}');saveDB();closeModal();toast('Ujian dihapus','info');render();" class="btn-fx px-5 py-2.5 rounded-2xl bg-softred text-white text-xs font-bold">Ya, Hapus</button>
          </div>
        </div>`);
    }

    // C. Pembuat Ujian (Pilihan Ganda HANYA A, B, C, D)
    function resetExamDraft() {
      examDraft = {
        id: null, title: '', subject: DB.subjects[0], className: DB.classes[0],
        teacherName: currentUser.name, date: new Date().toISOString().slice(0, 10),
        startTime: '08:00', endTime: '09:30', duration: 45, status: 'akan_datang',
        instructions: 'Kerjakan dengan jujur dan teliti. Dilarang meninggalkan halaman ujian.',
        shuffleQuestions: false, shuffleOptions: false, antiCheatMode: 'autosubmit',
        maxViolations: 3, maxRetakes: 1, publishGrade: true, showAnswers: false, showExplanation: false,
        kkm: DB.settings.defaultKKM || 75,
        questions: [{ id: uid('q'), type: 'pg', weight: 25, text: '', image: '', options: ['', '', '', ''], correctIndex: 0, explanation: '' }]
      };
    }
    function editExistingExam(id) {
      const ex = DB.exams.find(e => e.id === id);
      if (!ex) return;
      examDraft = JSON.parse(JSON.stringify(ex));
      examDraft.questions.forEach(q => {
        if ((q.type === 'pg' || q.type === 'multi') && q.options.length > 4) q.options = q.options.slice(0, 4);
      });
      currentView = 'buat_ujian';
      render();
    }
    function addDraftQuestion(type) {
      const q = { id: uid('q'), type, weight: 25, text: '', image: '', explanation: '' };
      if (type === 'pg') { q.options = ['', '', '', '']; q.correctIndex = 0; }
      if (type === 'multi') { q.options = ['', '', '', '']; q.correctIndices = [0]; }
      if (type === 'tf') { q.correctBool = true; }
      examDraft.questions.push(q);
      render();
    }
    function removeDraftQuestion(idx) { examDraft.questions.splice(idx, 1); render(); }
    function duplicateDraftQuestion(idx) {
      const copy = JSON.parse(JSON.stringify(examDraft.questions[idx]));
      copy.id = uid('q');
      examDraft.questions.splice(idx + 1, 0, copy);
      toast('Soal diduplikasi', 'info'); render();
    }
    function moveDraftQuestion(idx, dir) {
      const t = idx + dir;
      if (t < 0 || t >= examDraft.questions.length) return;
      [examDraft.questions[idx], examDraft.questions[t]] = [examDraft.questions[t], examDraft.questions[idx]];
      render();
    }
    function saveQuestionToBank(idx) {
      const q = examDraft.questions[idx];
      if (!q.text.trim()) return toast('Isi pertanyaan terlebih dahulu.', 'warn');
      DB.bankQuestions.unshift({ ...JSON.parse(JSON.stringify(q)), id: uid('bq'), subject: examDraft.subject });
      saveDB(); toast('Soal disimpan ke Bank Soal.', 'success');
    }
    function handleQuestionImageUpload(idx, inputEl) {
      const file = inputEl.files && inputEl.files[0];
      if (!file) return;
      if (!['image/jpeg', 'image/png', 'image/webp'].includes(file.type)) return toast('Format harus JPG, PNG, atau WEBP.', 'danger');
      if (file.size > 2 * 1024 * 1024) return toast('Ukuran gambar maksimal 2MB.', 'warn');
      const reader = new FileReader();
      reader.onload = (e) => { examDraft.questions[idx].image = e.target.result; toast('Gambar diunggah.', 'success'); render(); };
      reader.readAsDataURL(file);
    }
    function toggleMultiCorrect(qIdx, optIdx) {
      const q = examDraft.questions[qIdx];
      q.correctIndices = Array.isArray(q.correctIndices) ? q.correctIndices : [];
      const pos = q.correctIndices.indexOf(optIdx);
      if (pos >= 0) q.correctIndices.splice(pos, 1); else q.correctIndices.push(optIdx);
      q.correctIndices.sort();
    }
    function saveExamDraft() {
      if (!examDraft.title.trim()) return toast('Nama ujian wajib diisi.', 'warn');
      if (!examDraft.questions.length) return toast('Tambahkan minimal 1 soal.', 'warn');
      const now = Date.now();
      if (examDraft.id) {
        const i = DB.exams.findIndex(e => e.id === examDraft.id);
        if (i >= 0) DB.exams[i] = { ...examDraft };
        toast('Perubahan ujian disimpan.', 'success');
      } else {
        DB.exams.unshift({ ...examDraft, id: uid('ex'), accessCode: generateAccessCode(), codeExpiresAt: now + 10 * 60 * 1000 });
        toast('Ujian baru diterbitkan.', 'success');
      }
      saveDB(); examDraft = null; navigate('jadwal');
    }

    function renderTeacherExamBuilder() {
      if (!examDraft) resetExamDraft();
      const typeLabel = { pg: 'Pilihan Ganda (A–D)', multi: 'Jawaban > 1', tf: 'Benar / Salah', essay: 'Essay' };

      return `
      <div class="space-y-6">
        <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-5 sm:p-6 border border-slate-200/70 dark:border-white/10 shadow-card space-y-5">
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div>
              <h2 class="text-lg font-extrabold">${examDraft.id ? 'Edit Ujian' : 'Buat Ujian Baru'}</h2>
              <p class="text-xs text-charcoal-muted">Pilihan ganda menggunakan 4 opsi (A, B, C, D).</p>
            </div>
            <button onclick="saveExamDraft()" class="btn-fx px-5 py-2.5 rounded-2xl bg-forest hover:bg-forest-light text-white text-xs font-bold shadow-md">Simpan & Terbitkan</button>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
            <div class="sm:col-span-2">
              <label class="text-xs font-semibold block mb-1">Nama Ujian</label>
              <input value="${esc(examDraft.title)}" oninput="examDraft.title=this.value" placeholder="Contoh: PTS Ilmu Pengetahuan Alam" class="w-full px-3.5 py-2.5 rounded-xl bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 text-sm outline-none focus:border-forest" />
            </div>
            <div>
              <label class="text-xs font-semibold block mb-1">Mata Pelajaran</label>
              <select onchange="examDraft.subject=this.value" class="w-full px-3.5 py-2.5 rounded-xl bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 text-sm outline-none">
                ${DB.subjects.map(s => `<option value="${s}" ${examDraft.subject === s ? 'selected' : ''}>${s}</option>`).join('')}
              </select>
            </div>
            <div>
              <label class="text-xs font-semibold block mb-1">Kelas</label>
              <select onchange="examDraft.className=this.value" class="w-full px-3.5 py-2.5 rounded-xl bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 text-sm outline-none">
                ${DB.classes.map(c => `<option value="${c}" ${examDraft.className === c ? 'selected' : ''}>${c}</option>`).join('')}
              </select>
            </div>
            <div>
              <label class="text-xs font-semibold block mb-1">Tanggal</label>
              <input type="date" value="${esc(examDraft.date)}" onchange="examDraft.date=this.value" class="w-full px-3.5 py-2.5 rounded-xl bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 text-sm" />
            </div>
            <div>
              <label class="text-xs font-semibold block mb-1">Durasi (menit)</label>
              <input type="number" min="1" value="${examDraft.duration}" oninput="examDraft.duration=Number(this.value)||30" class="w-full px-3.5 py-2.5 rounded-xl bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 text-sm" />
            </div>
            <div>
              <label class="text-xs font-semibold block mb-1">Mode Anti-Cheating</label>
              <select onchange="examDraft.antiCheatMode=this.value" class="w-full px-3.5 py-2.5 rounded-xl bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 text-xs font-semibold">
                <option value="autosubmit" ${examDraft.antiCheatMode === 'autosubmit' ? 'selected' : ''}>Auto-Submit Pelanggaran</option>
                <option value="warning" ${examDraft.antiCheatMode === 'warning' ? 'selected' : ''}>Mode Peringatan</option>
              </select>
            </div>
            <div>
              <label class="text-xs font-semibold block mb-1">Batas Pelanggaran</label>
              <input type="number" min="1" max="10" value="${examDraft.maxViolations}" oninput="examDraft.maxViolations=Number(this.value)||3" class="w-full px-3.5 py-2.5 rounded-xl bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 text-sm font-bold" />
            </div>
          </div>
        </div>

        <div class="space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 class="font-extrabold text-base">Daftar Soal (${examDraft.questions.length})</h3>
            <div class="flex flex-wrap gap-2">
              <button onclick="addDraftQuestion('pg')" class="btn-fx px-3 py-2 rounded-xl bg-forest-soft text-forest text-xs font-bold">+ Pilihan Ganda</button>
              <button onclick="addDraftQuestion('multi')" class="btn-fx px-3 py-2 rounded-xl bg-forest-soft text-forest text-xs font-bold">+ Jawaban &gt;1</button>
              <button onclick="addDraftQuestion('tf')" class="btn-fx px-3 py-2 rounded-xl bg-forest-soft text-forest text-xs font-bold">+ Benar/Salah</button>
              <button onclick="addDraftQuestion('essay')" class="btn-fx px-3 py-2 rounded-xl bg-forest-soft text-forest text-xs font-bold">+ Essay</button>
            </div>
          </div>

          ${examDraft.questions.map((q, idx) => `
            <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-slate-200/70 dark:border-white/10 shadow-card space-y-4">
              <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b border-slate-100 dark:border-white/10">
                <div class="flex items-center gap-2">
                  <span class="w-7 h-7 rounded-xl bg-forest text-white text-xs font-extrabold flex items-center justify-center">${idx + 1}</span>
                  <span class="px-2.5 py-1 rounded-full bg-sage-light/70 dark:bg-white/10 text-xs font-bold">${typeLabel[q.type]}</span>
                  <input type="number" min="1" value="${q.weight}" oninput="examDraft.questions[${idx}].weight=Number(this.value)||0" class="w-16 px-2 py-1 rounded-lg bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 text-xs font-bold text-center" title="Bobot Nilai" />
                </div>
                <div class="flex items-center gap-1">
                  <button onclick="moveDraftQuestion(${idx},-1)" class="btn-fx px-2 py-1 rounded-lg bg-warm dark:bg-white/5 text-xs font-bold">Naik</button>
                  <button onclick="moveDraftQuestion(${idx},1)" class="btn-fx px-2 py-1 rounded-lg bg-warm dark:bg-white/5 text-xs font-bold">Turun</button>
                  <button onclick="saveQuestionToBank(${idx})" class="btn-fx px-2.5 py-1 rounded-lg bg-forest-soft text-forest text-[11px] font-bold">Simpan Bank</button>
                  <button onclick="duplicateDraftQuestion(${idx})" class="btn-fx px-2.5 py-1 rounded-lg bg-warm dark:bg-white/5 text-[11px] font-bold">Salin</button>
                  <button onclick="removeDraftQuestion(${idx})" class="btn-fx px-2.5 py-1 rounded-lg bg-softred-soft text-softred text-[11px] font-bold">Hapus</button>
                </div>
              </div>
              <textarea rows="2" placeholder="Tuliskan pertanyaan..." oninput="examDraft.questions[${idx}].text=this.value" class="w-full px-4 py-3 rounded-2xl bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 text-sm outline-none focus:border-forest">${esc(q.text)}</textarea>
              <div class="flex flex-wrap items-center gap-3">
                <label class="cursor-pointer inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-warm dark:bg-white/5 border border-dashed border-sage text-xs font-bold">
                  ${q.image ? 'Ganti Gambar' : 'Upload Gambar (JPG/PNG/WEBP)'}
                  <input type="file" accept="image/jpeg,image/png,image/webp" class="hidden" onchange="handleQuestionImageUpload(${idx}, this)" />
                </label>
                ${q.image ? `<div class="relative inline-block"><img src="${q.image}" class="h-20 rounded-xl border object-cover" /><button onclick="examDraft.questions[${idx}].image='';render()" class="absolute -top-2 -right-2 w-6 h-6 rounded-full bg-softred text-white text-xs font-bold">x</button></div>` : ''}
              </div>
              ${q.type === 'pg' ? `
                <div class="space-y-2">
                  ${q.options.slice(0, 4).map((o, oi) => `
                    <div class="flex items-center gap-2.5">
                      <input type="radio" name="correct_${q.id}" ${q.correctIndex === oi ? 'checked' : ''} onchange="examDraft.questions[${idx}].correctIndex=${oi}" class="accent-forest w-4 h-4" />
                      <span class="w-6 text-xs font-extrabold">${String.fromCharCode(65 + oi)}.</span>
                      <input value="${esc(o)}" oninput="examDraft.questions[${idx}].options[${oi}]=this.value" placeholder="Pilihan ${String.fromCharCode(65 + oi)}" class="flex-1 px-3 py-2 rounded-xl bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 text-xs outline-none focus:border-forest" />
                    </div>`).join('')}
                </div>` : ''}
              ${q.type === 'multi' ? `
                <div class="space-y-2">
                  ${q.options.slice(0, 4).map((o, oi) => `
                    <div class="flex items-center gap-2.5">
                      <input type="checkbox" ${(q.correctIndices || []).includes(oi) ? 'checked' : ''} onchange="toggleMultiCorrect(${idx},${oi})" class="accent-forest w-4 h-4" />
                      <span class="w-6 text-xs font-extrabold">${String.fromCharCode(65 + oi)}.</span>
                      <input value="${esc(o)}" oninput="examDraft.questions[${idx}].options[${oi}]=this.value" placeholder="Pilihan ${String.fromCharCode(65 + oi)}" class="flex-1 px-3 py-2 rounded-xl bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 text-xs outline-none focus:border-forest" />
                    </div>`).join('')}
                </div>` : ''}
              ${q.type === 'tf' ? `
                <div class="flex items-center gap-4 text-xs font-bold">
                  <label class="flex items-center gap-2 cursor-pointer"><input type="radio" name="tf_${q.id}" ${q.correctBool === true ? 'checked' : ''} onchange="examDraft.questions[${idx}].correctBool=true" class="accent-forest"> Benar</label>
                  <label class="flex items-center gap-2 cursor-pointer"><input type="radio" name="tf_${q.id}" ${q.correctBool === false ? 'checked' : ''} onchange="examDraft.questions[${idx}].correctBool=false" class="accent-forest"> Salah</label>
                </div>` : ''}
            </div>`).join('')}
        </div>
      </div>`;
    }

    // D. Bank Soal
    function renderTeacherBankSoal() {
      const filtered = DB.bankQuestions.filter(b => b.text.toLowerCase().includes(bankSearch.toLowerCase()) || b.subject.toLowerCase().includes(bankSearch.toLowerCase()));
      return `
      <div class="space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <input value="${esc(bankSearch)}" oninput="bankSearch=this.value;render()" placeholder="Cari soal atau mata pelajaran..." class="w-full sm:w-80 px-4 py-2.5 rounded-2xl bg-white dark:bg-[#1B2420] border border-slate-200 dark:border-white/10 text-sm outline-none focus:border-forest" />
          <span class="text-xs font-semibold text-charcoal-muted">${filtered.length} soal tersimpan</span>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          ${filtered.map(bq => `
            <div class="card-fx bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-slate-200/70 dark:border-white/10 shadow-card space-y-2.5">
              <div class="flex items-center justify-between">
                <span class="px-2.5 py-0.5 rounded-full bg-forest-soft text-forest text-[10px] font-bold uppercase">${bq.type} • ${esc(bq.subject)}</span>
                <button onclick="DB.bankQuestions=DB.bankQuestions.filter(x=>x.id!=='${bq.id}');saveDB();render()" class="text-softred text-xs font-bold hover:underline">Hapus</button>
              </div>
              <p class="text-sm font-medium">${esc(bq.text)}</p>
            </div>`).join('')}
        </div>
      </div>`;
    }

    // E. Hasil Ujian
    function renderTeacherResults() {
      const selectedExamId = selectedDetailExamId || DB.exams[0]?.id || 'semua';
      const selectedExam = DB.exams.find(e => e.id === selectedExamId);
      let rows = [...DB.attempts];
      if (selectedExamId !== 'semua') rows = rows.filter(a => a.examId === selectedExamId);
      rows.sort((a, b) => (b.score || 0) - (a.score || 0));
      const notDone = selectedExam ? getNotSubmittedStudents(selectedExam) : [];

      return `
      <div class="space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div class="flex flex-wrap items-center gap-2">
            <select onchange="selectedDetailExamId=this.value;render()" class="px-4 py-2.5 rounded-2xl bg-white dark:bg-[#1B2420] border border-slate-200 dark:border-white/10 text-xs font-bold outline-none">
              <option value="semua" ${selectedExamId === 'semua' ? 'selected' : ''}>Semua Ujian</option>
              ${DB.exams.map(e => `<option value="${e.id}" ${selectedExamId === e.id ? 'selected' : ''}>${esc(e.title)} (${e.className})</option>`).join('')}
            </select>
            <div class="inline-flex rounded-2xl bg-white dark:bg-[#1B2420] p-1 border border-slate-200 dark:border-white/10">
              <button onclick="resultsTab='peringkat';render()" class="btn-fx px-3.5 py-1.5 rounded-xl text-xs font-bold ${resultsTab === 'peringkat' ? 'bg-forest text-white' : 'text-charcoal-muted'}">Sudah (${rows.length})</button>
              <button onclick="resultsTab='belum';render()" class="btn-fx px-3.5 py-1.5 rounded-xl text-xs font-bold ${resultsTab === 'belum' ? 'bg-softred text-white' : 'text-charcoal-muted'}">Belum (${notDone.length})</button>
            </div>
          </div>
          <button onclick="exportResultsCSV()" class="btn-fx inline-flex items-center gap-1.5 px-4 py-2.5 rounded-2xl bg-forest text-white text-xs font-bold">${ICONS.download} Export CSV</button>
        </div>

        ${resultsTab === 'peringkat' ? `
          <div class="bg-white dark:bg-[#1B2420] rounded-3xl border border-slate-200/70 dark:border-white/10 shadow-card overflow-x-auto">
            <table class="w-full text-left text-xs sm:text-sm">
              <thead class="bg-warm dark:bg-white/5 text-charcoal-muted text-[11px] uppercase">
                <tr><th class="px-4 py-3.5">Rank</th><th class="px-4 py-3.5">Siswa</th><th class="px-4 py-3.5">Ujian</th><th class="px-4 py-3.5">Nilai</th><th class="px-4 py-3.5">Status</th><th class="px-4 py-3.5 text-right">Aksi</th></tr>
              </thead>
              <tbody class="divide-y divide-slate-100 dark:divide-white/5">
                ${rows.map((a, idx) => {
                  const ex = DB.exams.find(e => e.id === a.examId);
                  return `
                  <tr class="hover:bg-warm/60 dark:hover:bg-white/5">
                    <td class="px-4 py-3.5 font-extrabold">#${idx + 1}</td>
                    <td class="px-4 py-3.5"><div class="font-bold">${esc(a.studentName)}</div><div class="text-[11px] text-charcoal-muted">NIS ${esc(a.studentUserId)} • ${esc(a.className)}</div></td>
                    <td class="px-4 py-3.5 text-xs">${esc(ex?.title || '-')}</td>
                    <td class="px-4 py-3.5 font-extrabold text-forest dark:text-sage">${a.score}</td>
                    <td class="px-4 py-3.5 text-xs">${a.violationReason ? '<span class="text-softred font-bold">Auto-Submit</span>' : 'Terkumpul'}</td>
                    <td class="px-4 py-3.5 text-right space-x-1 whitespace-nowrap">
                      <button onclick="openGradeAttemptModal('${a.id}')" class="btn-fx px-3 py-1.5 rounded-xl bg-forest-soft text-forest text-xs font-bold">Nilai / Detail</button>
                      <button onclick="grantRetake('${a.examId}','${a.studentUserId}','${esc(a.studentName)}')" class="btn-fx px-3 py-1.5 rounded-xl bg-amberaccent-soft text-amber-900 text-xs font-bold">Ulang</button>
                    </td>
                  </tr>`;
                }).join('') || `<tr><td colspan="6" class="py-10 text-center text-sm text-charcoal-muted">Belum ada hasil ujian.</td></tr>`}
              </tbody>
            </table>
          </div>` : `
          <div class="bg-white dark:bg-[#1B2420] rounded-3xl border border-slate-200/70 dark:border-white/10 shadow-card overflow-x-auto">
            <table class="w-full text-left text-xs sm:text-sm">
              <thead class="bg-warm dark:bg-white/5 text-charcoal-muted text-[11px] uppercase">
                <tr><th class="px-4 py-3">No</th><th class="px-4 py-3">NIS</th><th class="px-4 py-3">Nama Siswa</th><th class="px-4 py-3">Kelas</th><th class="px-4 py-3 text-right">Status</th></tr>
              </thead>
              <tbody class="divide-y divide-slate-100 dark:divide-white/5">
                ${notDone.map((s, idx) => `
                  <tr><td class="px-4 py-3">${idx + 1}</td><td class="px-4 py-3 font-mono text-xs">${esc(s.userId)}</td><td class="px-4 py-3 font-bold">${esc(s.name)}</td><td class="px-4 py-3">${esc(s.className)}</td><td class="px-4 py-3 text-right"><span class="px-2.5 py-1 rounded-full bg-amberaccent-soft text-amber-800 text-[11px] font-bold">Belum Mengerjakan</span></td></tr>`).join('') || `<tr><td colspan="5" class="py-10 text-center text-sm text-emerald-600 font-semibold">Semua siswa sudah mengumpulkan ujian.</td></tr>`}
              </tbody>
            </table>
          </div>`}
      </div>`;
    }

    function openGradeAttemptModal(attemptId) {
      const att = DB.attempts.find(a => a.id === attemptId);
      const ex = DB.exams.find(e => e.id === att?.examId);
      if (!att || !ex) return;
      openModal(`
        <div class="p-6 space-y-4">
          <div class="flex items-start justify-between">
            <div><h3 class="font-extrabold text-base">${esc(att.studentName)}</h3><p class="text-xs text-charcoal-muted">${esc(ex.title)} • Nilai: <b>${att.score}</b></p></div>
            <button onclick="closeModal()" class="p-1.5 rounded-xl hover:bg-warm">${ICONS.close}</button>
          </div>
          <div class="space-y-3 max-h-[48vh] overflow-y-auto pr-1">
            ${ex.questions.map((q, i) => `
              <div class="p-3.5 rounded-2xl bg-warm dark:bg-white/5 space-y-1.5 text-xs">
                <div class="font-bold text-forest dark:text-sage">Soal ${i + 1} (${q.type.toUpperCase()} • Bobot ${q.weight})</div>
                <p>${esc(q.text)}</p>
                ${q.type === 'essay' ? `<div class="flex items-center gap-2 pt-1"><span class="font-bold">Nilai (0-${q.weight}):</span><input id="essay_grade_${q.id}" type="number" min="0" max="${q.weight}" value="${att.essayGrades?.[q.id] ?? ''}" class="w-20 px-2 py-1 rounded-lg bg-white dark:bg-black/20 border font-bold text-center" /></div>` : ''}
              </div>`).join('')}
          </div>
          <textarea id="att_comment" rows="2" placeholder="Komentar guru..." class="w-full px-3 py-2 rounded-xl bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 text-xs">${esc(att.teacherComment || '')}</textarea>
          <div class="flex justify-end gap-2">
            <button onclick="closeModal()" class="btn-fx px-4 py-2 rounded-xl bg-slate-100 dark:bg-white/10 text-xs font-bold">Tutup</button>
            <button onclick="saveAttemptGrading('${att.id}')" class="btn-fx px-5 py-2 rounded-xl bg-forest text-white text-xs font-bold">Simpan Nilai</button>
          </div>
        </div>`, 'max-w-2xl');
    }
    function saveAttemptGrading(attemptId) {
      const att = DB.attempts.find(a => a.id === attemptId);
      const ex = DB.exams.find(e => e.id === att?.examId);
      if (!att || !ex) return;
      att.essayGrades = att.essayGrades || {};
      ex.questions.filter(q => q.type === 'essay').forEach(q => {
        const el = document.getElementById('essay_grade_' + q.id);
        if (el && el.value !== '') att.essayGrades[q.id] = Number(el.value);
      });
      att.teacherComment = document.getElementById('att_comment').value;
      att.score = calculateAttemptScore(ex, att.answers || {}, att.essayGrades);
      saveDB(); closeModal(); toast(`Nilai diperbarui: ${att.score}`, 'success'); render();
    }
    function grantRetake(examId, studentUserId, studentName) {
      DB.retakeGrants = DB.retakeGrants || {};
      DB.retakeGrants[`${examId}::${studentUserId}`] = true;
      saveDB(); toast(`Izin ulang diberikan kepada ${studentName}.`, 'success'); render();
    }
    function exportResultsCSV() {
      const lines = ['Ranking,NIS,Nama,Kelas,Nilai,Status'];
      [...DB.attempts].sort((a, b) => (b.score || 0) - (a.score || 0)).forEach((a, i) => {
        lines.push(`${i + 1},${a.studentUserId},"${a.studentName}",${a.className},${a.score},${a.violationReason ? 'Auto-Submit' : 'Selesai'}`);
      });
      const blob = new Blob([lines.join('\n')], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob); const el = document.createElement('a');
      el.href = url; el.download = 'hasil_ujian_sipintar.csv'; el.click(); URL.revokeObjectURL(url);
      toast('CSV berhasil diunduh.', 'success');
    }

    // F. Analisis Siswa
    function renderTeacherAnalytics() {
      const scores = DB.attempts.map(a => a.score || 0);
      const avg = scores.length ? Math.round(scores.reduce((a, b) => a + b, 0) / scores.length) : 0;
      const max = scores.length ? Math.max(...scores) : 0;
      const min = scores.length ? Math.min(...scores) : 0;
      const kkm = DB.settings.defaultKKM || 75;
      const passedPct = scores.length ? Math.round((scores.filter(s => s >= kkm).length / scores.length) * 100) : 0;
      return `
      <div class="space-y-6">
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
          <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-slate-200/70 dark:border-white/10"><div class="text-xs text-charcoal-muted">Rata-rata</div><div class="text-3xl font-extrabold text-forest dark:text-sage mt-1">${avg}</div></div>
          <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-slate-200/70 dark:border-white/10"><div class="text-xs text-charcoal-muted">Tertinggi</div><div class="text-3xl font-extrabold text-emerald-600 mt-1">${max}</div></div>
          <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-slate-200/70 dark:border-white/10"><div class="text-xs text-charcoal-muted">Terendah</div><div class="text-3xl font-extrabold text-softred mt-1">${min}</div></div>
          <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-slate-200/70 dark:border-white/10"><div class="text-xs text-charcoal-muted">Ketuntasan</div><div class="text-3xl font-extrabold text-amber-600 mt-1">${passedPct}%</div></div>
        </div>
        <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-6 border border-slate-200/70 dark:border-white/10 shadow-card">
          <h3 class="font-bold text-base mb-4">Distribusi Nilai Siswa</h3>
          <div class="h-72 relative"><canvas id="teacherBarChart"></canvas></div>
        </div>
      </div>`;
    }

    // G. Riwayat Pelanggaran
    function renderTeacherViolations() {
      return `
      <div class="bg-white dark:bg-[#1B2420] rounded-3xl border border-slate-200/70 dark:border-white/10 shadow-card overflow-x-auto">
        <table class="w-full text-left text-xs sm:text-sm">
          <thead class="bg-warm dark:bg-white/5 text-[11px] uppercase text-charcoal-muted">
            <tr><th class="px-4 py-3.5">Siswa</th><th class="px-4 py-3.5">Ujian</th><th class="px-4 py-3.5">Aktivitas</th><th class="px-4 py-3.5">Waktu</th><th class="px-4 py-3.5">Status</th><th class="px-4 py-3.5 text-right">Aksi</th></tr>
          </thead>
          <tbody class="divide-y divide-slate-100 dark:divide-white/5">
            ${DB.violations.map(v => `
              <tr>
                <td class="px-4 py-3.5"><div class="font-bold">${esc(v.studentName)}</div><div class="text-[11px] text-charcoal-muted">${esc(v.studentUserId)} • ${esc(v.className || '9A')}</div></td>
                <td class="px-4 py-3.5 text-xs">${esc(v.examTitle)}</td>
                <td class="px-4 py-3.5 text-xs font-medium">${esc(v.activity)} (x${v.count})</td>
                <td class="px-4 py-3.5 text-xs text-charcoal-muted">${fmtDateTime(v.time)}</td>
                <td class="px-4 py-3.5 text-xs">${v.confirmed ? '<span class="px-2 py-0.5 rounded-full bg-softred-soft text-softred font-bold">Dikonfirmasi</span>' : '<span class="px-2 py-0.5 rounded-full bg-amberaccent-soft text-amber-800 font-bold">Terdeteksi</span>'}</td>
                <td class="px-4 py-3.5 text-right"><button onclick="const x=DB.violations.find(i=>i.id==='${v.id}');if(x){x.confirmed=!x.confirmed;saveDB();render();}" class="btn-fx px-3 py-1.5 rounded-xl bg-warm dark:bg-white/10 text-xs font-bold">${v.confirmed ? 'Batalkan' : 'Konfirmasi'}</button></td>
              </tr>`).join('') || `<tr><td colspan="6" class="py-10 text-center text-sm text-charcoal-muted">Tidak ada catatan pelanggaran.</td></tr>`}
          </tbody>
        </table>
      </div>`;
    }

    // H. PENGATURAN + MANAJEMEN KELAS (9A - 9H)
    function renderTeacherSettings() {
      if (selectedClassManage) {
        const cls = selectedClassManage;
        const students = DB.users.filter(u => u.role === 'student' && u.className === cls);
        return `
        <div class="space-y-6 animate-fade-in">
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-3">
              <button onclick="selectedClassManage=null;render()" class="btn-fx p-2.5 rounded-2xl bg-white dark:bg-[#1B2420] border border-slate-200 dark:border-white/10">${ICONS.arrowLeft}</button>
              <div>
                <h2 class="text-xl font-extrabold">Kelas ${esc(cls)}</h2>
                <p class="text-xs text-charcoal-muted">${students.length} siswa terdaftar • Pantau ulangan, nilai, dan perkembangan belajar</p>
              </div>
            </div>
          </div>

          <!-- Form Tambah Siswa ke Kelas -->
          <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-slate-200/70 dark:border-white/10 shadow-card">
            <h3 class="font-bold text-sm mb-3">Tambah Siswa ke Kelas ${esc(cls)}</h3>
            <form onsubmit="addStudentToClass(event, '${esc(cls)}')" class="grid grid-cols-1 sm:grid-cols-4 gap-3">
              <input id="add-stu-name" type="text" required placeholder="Nama Lengkap Siswa" class="sm:col-span-2 px-4 py-2.5 rounded-xl bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 text-sm outline-none focus:border-forest" />
              <input id="add-stu-nis" type="text" required placeholder="NIS (contoh: 102601)" class="px-4 py-2.5 rounded-xl bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 text-sm outline-none focus:border-forest" />
              <button type="submit" class="btn-fx px-4 py-2.5 rounded-xl bg-forest hover:bg-forest-light text-white text-xs font-bold flex items-center justify-center gap-1.5">${ICONS.plus} Tambah</button>
            </form>
            <p class="text-[11px] text-charcoal-muted mt-2">Password default siswa baru: <b>siswa123</b></p>
          </div>

          <!-- Daftar Siswa + Ulangan yang Sudah Dikerjakan + Nilai + Perkembangan -->
          <div class="bg-white dark:bg-[#1B2420] rounded-3xl border border-slate-200/70 dark:border-white/10 shadow-card overflow-x-auto">
            <table class="w-full text-left text-xs sm:text-sm">
              <thead class="bg-warm dark:bg-white/5 text-[11px] uppercase text-charcoal-muted">
                <tr>
                  <th class="px-4 py-3.5">Siswa</th>
                  <th class="px-4 py-3.5">Ulangan Dikerjakan & Nilai</th>
                  <th class="px-4 py-3.5 text-center">Rata-rata</th>
                  <th class="px-4 py-3.5">Perkembangan</th>
                  <th class="px-4 py-3.5 text-right">Hapus</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100 dark:divide-white/5">
                ${students.map(s => {
                  const atts = DB.attempts.filter(a => a.studentUserId === s.userId);
                  const prog = getStudentProgressStatus(s.userId);
                  return `
                  <tr class="hover:bg-warm/60 dark:hover:bg-white/5">
                    <td class="px-4 py-3.5 whitespace-nowrap">
                      <div class="font-bold">${esc(s.name)}</div>
                      <div class="text-[11px] text-charcoal-muted">NIS ${esc(s.userId)}</div>
                    </td>
                    <td class="px-4 py-3.5">
                      ${atts.length ? `<div class="flex flex-wrap gap-1.5">${atts.map(a => {
                        const ex = DB.exams.find(e => e.id === a.examId);
                        return `<span class="px-2.5 py-1 rounded-xl bg-warm dark:bg-white/10 border border-slate-200/70 dark:border-white/10 text-[11px] font-semibold">${esc(ex?.subject || 'Ujian')}: <b class="text-forest dark:text-sage">${a.score}</b></span>`;
                      }).join('')}</div>` : `<span class="text-xs text-charcoal-muted italic">Belum mengerjakan ulangan</span>`}
                    </td>
                    <td class="px-4 py-3.5 text-center font-extrabold text-forest dark:text-sage">${prog.avg}</td>
                    <td class="px-4 py-3.5 whitespace-nowrap"><span class="px-2.5 py-1 rounded-full text-[11px] font-bold ${prog.cls}">${prog.label}</span></td>
                    <td class="px-4 py-3.5 text-right">
                      <button onclick="removeStudentFromClass('${s.userId}','${esc(s.name)}')" class="btn-fx p-2 rounded-xl bg-softred-soft text-softred" title="Hapus Siswa">${ICONS.trash}</button>
                    </td>
                  </tr>`;
                }).join('') || `<tr><td colspan="5" class="py-10 text-center text-sm text-charcoal-muted">Belum ada siswa di kelas ini.</td></tr>`}
              </tbody>
            </table>
          </div>
        </div>`;
      }

      return `
      <div class="space-y-6">
        <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-6 border border-slate-200/70 dark:border-white/10 shadow-card space-y-4">
          <div>
            <h2 class="text-lg font-extrabold">Kelas (9A – 9H)</h2>
            <p class="text-xs text-charcoal-muted mt-0.5">Klik salah satu kelas untuk melihat daftar siswa, menambah/menghapus nama, nilai ulangan, dan perkembangan belajarnya.</p>
          </div>
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-3.5">
            ${DB.classes.map(cls => {
              const count = DB.users.filter(u => u.role === 'student' && u.className === cls).length;
              return `
              <button onclick="selectedClassManage='${cls}';render()" class="card-fx btn-fx text-left p-5 rounded-3xl bg-warm dark:bg-white/5 border border-slate-200/70 dark:border-white/10 hover:border-forest">
                <div class="text-2xl font-extrabold text-forest dark:text-sage">${cls}</div>
                <div class="text-xs font-semibold text-charcoal-muted mt-1">${count} Siswa</div>
                <div class="text-[11px] font-bold text-forest dark:text-sage mt-3">Kelola kelas →</div>
              </button>`;
            }).join('')}
          </div>
        </div>

        <div class="max-w-xl bg-white dark:bg-[#1B2420] rounded-3xl p-6 border border-slate-200/70 dark:border-white/10 shadow-card space-y-4">
          <h3 class="font-extrabold text-base">Pengaturan Sekolah</h3>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <div class="sm:col-span-2">
              <label class="text-xs font-bold block mb-1">Nama Sekolah</label>
              <input value="${esc(DB.settings.schoolName)}" oninput="DB.settings.schoolName=this.value;saveDB()" class="w-full px-4 py-2.5 rounded-xl bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 text-sm" />
            </div>
            <div>
              <label class="text-xs font-bold block mb-1">KKM Default</label>
              <input type="number" min="1" max="100" value="${DB.settings.defaultKKM}" oninput="DB.settings.defaultKKM=Number(this.value)||75;saveDB()" class="w-full px-4 py-2.5 rounded-xl bg-warm dark:bg-black/20 border border-slate-200 dark:border-white/10 text-sm font-bold" />
            </div>
          </div>
          <div class="pt-3 border-t border-slate-100 dark:border-white/10 flex flex-wrap gap-3">
            <button onclick="toggleDarkMode()" class="btn-fx px-4 py-2.5 rounded-xl bg-forest-soft text-forest text-xs font-bold">Ubah Tema</button>
            <button onclick="resetAllData()" class="btn-fx px-4 py-2.5 rounded-xl bg-softred-soft text-softred text-xs font-bold">Reset Data Awal</button>
          </div>
        </div>
      </div>`;
    }

    async function addStudentToClass(e, className) {
      e.preventDefault();
      const name = document.getElementById('add-stu-name').value.trim();
      const nis = document.getElementById('add-stu-nis').value.trim().toUpperCase();
      if (!name || !nis) return;
      if (DB.users.some(u => u.userId.toUpperCase() === nis)) return toast(`NIS ${nis} sudah terdaftar.`, 'warn');
      const passHash = await hashPassword('siswa123');
      DB.users.push({ id: `u_s_${nis}`, userId: nis, passwordHash: passHash, role: 'student', name, className, avatar: getInitials(name) });
      saveDB();
      toast(`${name} ditambahkan ke Kelas ${className}.`, 'success');
      render();
    }
    function removeStudentFromClass(userId, name) {
      DB.users = DB.users.filter(u => u.userId !== userId);
      saveDB();
      toast(`${name} dihapus dari kelas.`, 'info');
      render();
    }
    async function resetAllData() {
      localStorage.removeItem(DB_KEY); localStorage.removeItem(SESSION_KEY);
      DB = await createSeedDB(); saveDB(); currentUser = null;
      toast('Data direset ke kondisi awal.', 'info'); render();
    }

    /* =====================================================================
       3. LAYOUT DASHBOARD SISWA
       ===================================================================== */
    function renderStudentLayout() {
      const navItems = [
        { id: 'beranda', label: 'Beranda', icon: ICONS.home },
        { id: 'jadwal', label: 'Jadwal', icon: ICONS.calendar },
        { id: 'hasil', label: 'Hasil', icon: ICONS.award },
        { id: 'perkembangan', label: 'Belajar', icon: ICONS.chart },
        { id: 'profil', label: 'Profil', icon: ICONS.user },
      ];
      let content = '';
      if (currentView === 'beranda') content = renderStudentHome();
      else if (currentView === 'jadwal') content = renderStudentSchedule();
      else if (currentView === 'hasil') content = renderStudentResults();
      else if (currentView === 'perkembangan') content = renderStudentProgress();
      else if (currentView === 'profil') content = renderStudentProfile();

      return `
      <div class="min-h-screen flex bg-warm dark:bg-warm-dark pb-20 lg:pb-0">
        <aside class="hidden lg:flex sticky top-0 h-screen w-64 bg-white dark:bg-[#17201C] border-r border-slate-200/70 dark:border-white/10 flex-col">
          <div class="p-5 flex items-center gap-3 border-b border-slate-100 dark:border-white/10">
            ${getLogoSVG(38, 'text-forest dark:text-sage', 3)}
            <div><div class="font-extrabold text-forest dark:text-sage text-lg leading-none">SIPINTAR</div><div class="text-[10px] text-charcoal-muted mt-1">Portal Siswa</div></div>
          </div>
          <nav class="flex-1 p-3 space-y-1">
            ${navItems.map(item => `
              <button onclick="navigate('${item.id}')" class="btn-fx w-full flex items-center gap-3 px-4 py-3 rounded-2xl text-sm font-semibold ${currentView === item.id ? 'bg-forest text-white shadow-md shadow-forest/20' : 'text-charcoal-muted dark:text-slate-300 hover:bg-forest-soft/70'}">
                ${item.icon}<span>${item.label}</span>
              </button>`).join('')}
          </nav>
          <div class="p-4 border-t border-slate-100 dark:border-white/10 space-y-2.5">
            <div class="flex items-center gap-3 px-2">
              <div class="w-9 h-9 rounded-full bg-amberaccent-soft text-amber-800 font-bold text-xs flex items-center justify-center">${esc(currentUser.avatar)}</div>
              <div class="min-w-0"><div class="text-xs font-bold truncate">${esc(currentUser.name)}</div><div class="text-[10px] text-charcoal-muted">Kelas ${esc(currentUser.className)}</div></div>
            </div>
            <div class="flex gap-2">
              <button onclick="toggleDarkMode()" class="btn-fx flex-1 py-2 rounded-xl bg-warm dark:bg-white/5 flex items-center justify-center">${document.documentElement.classList.contains('dark') ? ICONS.sun : ICONS.moon}</button>
              <button onclick="logout()" class="btn-fx flex-1 py-2 rounded-xl bg-softred-soft text-softred text-xs font-bold">Keluar</button>
            </div>
          </div>
        </aside>

        <div class="flex-1 min-w-0 flex flex-col">
          <header class="sticky top-0 z-20 bg-white/85 dark:bg-[#17201C]/85 backdrop-blur-md border-b border-slate-200/60 dark:border-white/10 px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <div class="flex items-center gap-2.5">
              <span class="lg:hidden">${getLogoSVG(28)}</span>
              <span class="font-extrabold text-forest dark:text-sage lg:hidden">SIPINTAR</span>
              <h1 class="hidden lg:block text-lg font-extrabold">${navItems.find(n => n.id === currentView)?.label || 'Beranda'}</h1>
            </div>
            <span class="px-3 py-1 rounded-full bg-forest-soft dark:bg-forest/25 text-forest dark:text-sage text-xs font-bold">Kelas ${esc(currentUser.className)}</span>
          </header>
          <main class="flex-1 p-4 sm:p-6 lg:p-8 max-w-5xl w-full mx-auto animate-fade-in">${content}</main>
        </div>

        <nav class="lg:hidden fixed bottom-0 inset-x-0 z-30 bg-white/95 dark:bg-[#17201C]/95 backdrop-blur-md border-t border-slate-200 dark:border-white/10 flex justify-around py-2">
          ${navItems.map(item => `
            <button onclick="navigate('${item.id}')" class="btn-fx flex flex-col items-center gap-1 px-3 py-1 text-[10px] font-bold ${currentView === item.id ? 'text-forest dark:text-sage' : 'text-charcoal-muted'}">
              ${item.icon}<span>${item.label}</span>
            </button>`).join('')}
        </nav>
      </div>`;
    }

    function canStudentTakeExam(ex) {
      if (ex.status !== 'berlangsung') return false;
      const done = DB.attempts.some(a => a.examId === ex.id && a.studentUserId === currentUser.userId);
      const granted = DB.retakeGrants && DB.retakeGrants[`${ex.id}::${currentUser.userId}`];
      return !done || !!granted;
    }

    function renderStudentHome() {
      const todayExams = DB.exams.filter(e => e.status === 'berlangsung' && e.className === currentUser.className);
      const myAttempts = DB.attempts.filter(a => a.studentUserId === currentUser.userId);
      const avg = myAttempts.length ? Math.round(myAttempts.reduce((a, b) => a + (b.score || 0), 0) / myAttempts.length) : 0;

      return `
      <div class="space-y-6">
        <div class="bg-gradient-to-br from-forest to-forest-light rounded-3xl p-6 sm:p-7 text-white shadow-soft flex items-center justify-between gap-4">
          <div class="space-y-1.5">
            <div class="inline-block px-3 py-1 rounded-full bg-white/15 text-[11px] font-semibold">Kelas ${esc(currentUser.className)} • NIS ${esc(currentUser.userId)}</div>
            <h2 class="text-2xl sm:text-3xl font-extrabold">Halo, ${esc(currentUser.name.split(' ')[0])}!</h2>
            <p class="text-xs sm:text-sm text-white/85">Belajar cerdas, kerjakan dengan tenang dan jujur.</p>
          </div>
          <div class="hidden sm:flex bg-white/10 p-3.5 rounded-3xl">${getLogoSVG(64, 'text-white', 2.6)}</div>
        </div>

        <div class="space-y-3">
          <h3 class="font-extrabold text-base">Ulangan Hari Ini</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            ${todayExams.map(ex => {
              const allowed = canStudentTakeExam(ex);
              return `
              <div class="card-fx bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-sage/60 dark:border-white/10 shadow-card flex flex-col justify-between gap-4">
                <div>
                  <span class="px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-700 text-[10px] font-bold">Sedang Berlangsung</span>
                  <h4 class="font-extrabold text-base mt-2">${esc(ex.subject)} — ${esc(ex.title)}</h4>
                  <p class="text-xs text-charcoal-muted mt-1">Guru: ${esc(ex.teacherName)} • ${ex.duration} menit • ${ex.questions.length} Soal</p>
                </div>
                <div class="flex items-center justify-between pt-2 border-t border-slate-100 dark:border-white/10">
                  <span class="text-xs font-semibold ${allowed ? 'text-amber-700' : 'text-emerald-600'}">${allowed ? 'Belum dikerjakan' : 'Sudah dikumpulkan'}</span>
                  ${allowed ? `<button onclick="openExamDetailModal('${ex.id}')" class="btn-fx px-5 py-2.5 rounded-2xl bg-forest hover:bg-forest-light text-white text-xs font-extrabold shadow-md">KERJAKAN</button>` : `<button onclick="navigate('hasil')" class="btn-fx px-4 py-2 rounded-2xl bg-forest-soft text-forest text-xs font-bold">Lihat Hasil</button>`}
                </div>
              </div>`;
            }).join('') || `<div class="col-span-full bg-white dark:bg-[#1B2420] rounded-3xl p-8 text-center border text-sm text-charcoal-muted">Tidak ada ulangan aktif hari ini.</div>`}
          </div>
        </div>

        <div class="grid grid-cols-2 gap-4">
          <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-slate-200/70 dark:border-white/10"><div class="text-xs text-charcoal-muted">Ujian Selesai</div><div class="text-3xl font-extrabold text-forest dark:text-sage mt-1">${myAttempts.length}</div></div>
          <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-slate-200/70 dark:border-white/10"><div class="text-xs text-charcoal-muted">Rata-rata Nilai</div><div class="text-3xl font-extrabold text-amber-600 mt-1">${avg}</div></div>
        </div>
      </div>`;
    }

    function renderStudentSchedule() {
      const list = DB.exams.filter(e => e.className === currentUser.className && e.status !== 'ditutup');
      return `
      <div class="space-y-4">
        <h2 class="font-extrabold text-lg">Jadwal Ulangan</h2>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          ${list.map(ex => {
            const allowed = canStudentTakeExam(ex);
            return `
            <div class="card-fx bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-slate-200/70 dark:border-white/10 shadow-card space-y-3">
              <div class="flex items-center justify-between">
                <span class="px-2.5 py-1 rounded-full text-[10px] font-bold ${ex.status === 'berlangsung' ? 'bg-emerald-100 text-emerald-700' : 'bg-slate-100 text-slate-600'}">${ex.status.replace('_', ' ').toUpperCase()}</span>
                <span class="text-xs text-charcoal-muted">${fmtDate(ex.date)}</span>
              </div>
              <div><h3 class="font-extrabold text-base">${esc(ex.title)}</h3><p class="text-xs text-charcoal-muted mt-0.5">${esc(ex.subject)} • ${ex.duration} menit • ${ex.questions.length} Soal</p></div>
              ${allowed ? `<button onclick="openExamDetailModal('${ex.id}')" class="btn-fx w-full py-2.5 rounded-2xl bg-forest text-white text-xs font-extrabold">KERJAKAN</button>` : `<div class="text-center py-2 rounded-2xl bg-warm dark:bg-white/5 text-xs font-semibold text-charcoal-muted">${ex.status === 'akan_datang' ? 'Belum dimulai' : 'Selesai'}</div>`}
            </div>`;
          }).join('')}
        </div>
      </div>`;
    }

    function openExamDetailModal(examId) {
      const ex = DB.exams.find(e => e.id === examId);
      if (!ex) return;
      openModal(`
        <div class="p-6 space-y-5">
          <div class="flex items-center justify-between">
            <span class="px-3 py-1 rounded-full bg-forest-soft text-forest text-xs font-bold">${esc(ex.subject)}</span>
            <button onclick="closeModal()" class="p-1.5 rounded-xl hover:bg-warm">${ICONS.close}</button>
          </div>
          <div><h3 class="text-xl font-extrabold">${esc(ex.title)}</h3><p class="text-xs text-charcoal-muted mt-1">Guru: ${esc(ex.teacherName)} • <b>${ex.duration} menit</b> • <b>${ex.questions.length} soal</b></p></div>
          <div class="p-4 rounded-2xl bg-softred-soft dark:bg-softred/15 border border-softred/30 text-xs text-softred leading-relaxed">
            <b>Peraturan Ujian:</b> Dilarang berpindah tab, meminimalkan browser, atau keluar dari mode layar penuh. Setiap aktivitas akan memunculkan peringatan layar penuh dan dicatat oleh sistem.
          </div>
          <div class="flex gap-2 justify-end">
            <button onclick="closeModal()" class="btn-fx px-4 py-2.5 rounded-2xl bg-slate-100 dark:bg-white/10 text-xs font-bold">Batal</button>
            <button onclick="openAccessCodeModal('${ex.id}')" class="btn-fx px-6 py-2.5 rounded-2xl bg-forest text-white text-xs font-extrabold">MULAI UJIAN</button>
          </div>
        </div>`);
    }

    function openAccessCodeModal(examId) {
      openModal(`
        <div class="p-6 space-y-4 text-center">
          <h3 class="text-lg font-extrabold">Masukkan Kode Sesi Ujian</h3>
          <p class="text-xs text-charcoal-muted">Masukkan kode aktif dari guru pengawas di kelas.</p>
          <input id="student-code-input" maxlength="6" placeholder="KODE SESI" class="w-full text-center uppercase tracking-[0.28em] font-extrabold text-xl px-4 py-3.5 rounded-2xl bg-warm dark:bg-black/20 border-2 border-sage focus:border-forest outline-none" />
          <div id="code-err" class="hidden text-xs text-softred font-bold"></div>
          <div class="flex gap-2 justify-center pt-2">
            <button onclick="closeModal()" class="btn-fx px-5 py-2.5 rounded-2xl bg-slate-100 dark:bg-white/10 text-xs font-bold">Batal</button>
            <button onclick="verifyAndStartExam('${examId}')" class="btn-fx px-6 py-2.5 rounded-2xl bg-forest text-white text-xs font-extrabold">MULAI</button>
          </div>
        </div>`);
    }

    function verifyAndStartExam(examId) {
      refreshExpiredAccessCodes();
      const ex = DB.exams.find(e => e.id === examId);
      const inp = document.getElementById('student-code-input').value.trim().toUpperCase();
      const err = document.getElementById('code-err');
      codeFailCount[examId] = codeFailCount[examId] || 0;
      if (codeFailCount[examId] >= 5) { err.textContent = 'Terlalu banyak percobaan salah.'; err.classList.remove('hidden'); return; }
      if (!ex || inp !== ex.accessCode) { codeFailCount[examId]++; err.textContent = `Kode salah atau kedaluwarsa (sisa: ${5 - codeFailCount[examId]}).`; err.classList.remove('hidden'); return; }

      const prevCount = DB.attempts.filter(a => a.examId === ex.id && a.studentUserId === currentUser.userId).length;
      const now = Date.now();
      DB.activeExamSession = {
        examId: ex.id, studentUserId: currentUser.userId, studentName: currentUser.name, className: currentUser.className,
        attemptNumber: prevCount + 1, startedAtMs: now, endAtMs: now + ex.duration * 60 * 1000,
        questionOrder: ex.shuffleQuestions ? [...ex.questions.map(q => q.id)].sort(() => Math.random() - 0.5) : ex.questions.map(q => q.id),
        currentIndex: 0, answers: {}, flagged: {}, violations: 0,
      };
      if (DB.retakeGrants) delete DB.retakeGrants[`${ex.id}::${currentUser.userId}`];
      examAlertFlags = { m10: false, m5: false, m1: false, half: false, left5: false, all: false };
      saveDB(); closeModal();
      try { if (document.documentElement.requestFullscreen) document.documentElement.requestFullscreen().catch(() => {}); } catch (e) {}
      render();
    }

    function renderStudentResults() {
      const list = DB.attempts.filter(a => a.studentUserId === currentUser.userId).sort((a, b) => new Date(b.submittedAt) - new Date(a.submittedAt));
      return `
      <div class="space-y-4">
        <h2 class="font-extrabold text-lg">Hasil Ujian Saya</h2>
        <div class="space-y-3">
          ${list.map(a => {
            const ex = DB.exams.find(e => e.id === a.examId);
            const passed = (a.score || 0) >= (ex?.kkm || DB.settings.defaultKKM);
            return `
            <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-5 border border-slate-200/70 dark:border-white/10 shadow-card flex items-center justify-between gap-4">
              <div>
                <div class="text-xs font-bold text-forest dark:text-sage">${esc(ex?.subject || '-')}</div>
                <h3 class="font-extrabold text-base">${esc(ex?.title || '-')}</h3>
                <p class="text-xs text-charcoal-muted mt-0.5">${fmtDateTime(a.submittedAt)}</p>
              </div>
              <div class="text-right">
                <div class="text-3xl font-extrabold ${passed ? 'text-forest dark:text-sage' : 'text-softred'}">${a.score}</div>
                <div class="text-[11px] font-bold ${passed ? 'text-emerald-600' : 'text-softred'}">${passed ? 'Tuntas' : 'Belum Tuntas'}</div>
              </div>
            </div>`;
          }).join('') || `<div class="bg-white dark:bg-[#1B2420] rounded-3xl p-10 text-center border text-sm text-charcoal-muted">Belum ada riwayat hasil ujian.</div>`}
        </div>
      </div>`;
    }

    function renderStudentProgress() {
      return `
      <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-6 border border-slate-200/70 dark:border-white/10 shadow-card">
        <h2 class="font-extrabold text-base mb-4">Perkembangan Nilai</h2>
        <div class="h-64 relative"><canvas id="studentProgressChart"></canvas></div>
      </div>`;
    }

    // PROFIL SISWA KEREN DENGAN KARTU MOTIVASI
    function renderStudentProfile() {
      const my = DB.attempts.filter(a => a.studentUserId === currentUser.userId);
      const avg = my.length ? Math.round(my.reduce((s, a) => s + (a.score || 0), 0) / my.length) : 0;
      const highest = my.length ? Math.max(...my.map(a => a.score || 0)) : 0;
      const quote = MOTIVATION_QUOTES[quoteIndex % MOTIVATION_QUOTES.length];

      return `
      <div class="max-w-2xl mx-auto space-y-5">
        <div class="bg-gradient-to-br from-forest via-forest to-forest-light rounded-3xl p-7 text-white shadow-soft flex flex-col sm:flex-row items-center gap-6">
          <div class="w-24 h-24 rounded-3xl bg-white/15 backdrop-blur-sm border border-white/20 flex items-center justify-center text-3xl font-extrabold shrink-0">
            ${esc(currentUser.avatar)}
          </div>
          <div class="text-center sm:text-left space-y-1">
            <span class="inline-block px-3 py-1 rounded-full bg-white/15 text-[11px] font-bold">Siswa Aktif • Kelas ${esc(currentUser.className)}</span>
            <h2 class="text-2xl font-extrabold">${esc(currentUser.name)}</h2>
            <p class="text-xs text-white/80">NIS: ${esc(currentUser.userId)} • ${esc(DB.settings.schoolName)}</p>
          </div>
        </div>

        <div class="grid grid-cols-3 gap-3 sm:gap-4">
          <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-4 sm:p-5 border border-slate-200/70 dark:border-white/10 text-center">
            <div class="text-[11px] font-semibold text-charcoal-muted">Ujian Selesai</div>
            <div class="text-2xl font-extrabold text-forest dark:text-sage mt-1">${my.length}</div>
          </div>
          <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-4 sm:p-5 border border-slate-200/70 dark:border-white/10 text-center">
            <div class="text-[11px] font-semibold text-charcoal-muted">Rata-rata</div>
            <div class="text-2xl font-extrabold text-amber-600 mt-1">${avg}</div>
          </div>
          <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-4 sm:p-5 border border-slate-200/70 dark:border-white/10 text-center">
            <div class="text-[11px] font-semibold text-charcoal-muted">Tertinggi</div>
            <div class="text-2xl font-extrabold text-emerald-600 mt-1">${highest}</div>
          </div>
        </div>

        <!-- Kartu Motivasi Belajar -->
        <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-6 border border-sage/60 dark:border-white/10 shadow-card space-y-4">
          <div class="flex items-center justify-between">
            <span class="text-xs font-extrabold uppercase tracking-wider text-forest dark:text-sage">Motivasi Hari Ini</span>
            <button onclick="quoteIndex=(quoteIndex+1)%${MOTIVATION_QUOTES.length};render()" class="btn-fx inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-forest-soft text-forest text-xs font-bold">${ICONS.refresh} Acak Pesan</button>
          </div>
          <p class="text-base sm:text-lg font-semibold leading-relaxed text-charcoal dark:text-slate-100">"${esc(quote)}"</p>
        </div>

        <div class="flex gap-3 justify-center pt-2">
          <button onclick="toggleDarkMode()" class="btn-fx px-5 py-2.5 rounded-2xl bg-white dark:bg-[#1B2420] border border-slate-200 dark:border-white/10 text-xs font-bold flex items-center gap-2">
            ${document.documentElement.classList.contains('dark') ? ICONS.sun + ' Mode Terang' : ICONS.moon + ' Mode Gelap'}
          </button>
          <button onclick="logout()" class="btn-fx px-6 py-2.5 rounded-2xl bg-softred text-white text-xs font-bold flex items-center gap-2">${ICONS.logout} Keluar Akun</button>
        </div>
      </div>`;
    }

    /* =====================================================================
       4. HALAMAN PENGERJAAN UJIAN SIMPEL & ANTI-CHEATING RESPONSIF
       ===================================================================== */
    function renderExamTakingPage() {
      const sess = DB.activeExamSession;
      const ex = DB.exams.find(e => e.id === sess.examId);
      if (!ex) return '';
      const qId = sess.questionOrder[sess.currentIndex];
      const q = ex.questions.find(item => item.id === qId) || ex.questions[0];
      const ans = sess.answers[q.id];
      const total = sess.questionOrder.length;
      const answeredCount = sess.questionOrder.filter(id => {
        const v = sess.answers[id];
        return v !== undefined && v !== null && v !== '' && !(Array.isArray(v) && v.length === 0);
      }).length;
      const pct = Math.round((answeredCount / total) * 100);
      const isFlagged = !!sess.flagged[q.id];
      const remainSec = Math.max(0, Math.floor((sess.endAtMs - Date.now()) / 1000));
      const mm = String(Math.floor(remainSec / 60)).padStart(2, '0');
      const ss = String(remainSec % 60).padStart(2, '0');
      const isDanger = remainSec <= 600;

      return `
      <div class="min-h-screen flex flex-col bg-warm dark:bg-warm-dark">
        <header class="sticky top-0 z-30 bg-white/95 dark:bg-[#17201C]/95 backdrop-blur-md border-b border-slate-200/70 dark:border-white/10 px-4 sm:px-8 py-3.5 flex items-center justify-between gap-3">
          <div class="flex items-center gap-3 min-w-0">
            ${getLogoSVG(30)}
            <div class="min-w-0">
              <div class="font-extrabold text-sm truncate">${esc(ex.subject)} — ${esc(ex.title)}</div>
              <div class="text-[11px] text-charcoal-muted truncate">${esc(currentUser.name)} • ${answeredCount}/${total} soal selesai</div>
            </div>
          </div>
          <div id="exam-timer-badge" class="px-4 py-1.5 rounded-2xl font-extrabold text-sm tracking-wider ${isDanger ? 'bg-softred text-white timer-danger' : 'bg-forest text-white'}">${mm}:${ss}</div>
        </header>

        <div class="h-1.5 bg-slate-200/70 dark:bg-white/10 w-full"><div class="h-full bg-forest dark:bg-sage transition-all duration-300" style="width:${pct}%"></div></div>

        <main class="flex-1 max-w-3xl w-full mx-auto p-4 sm:p-6 flex flex-col gap-5 justify-between">
          <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-6 sm:p-8 border border-slate-200/60 dark:border-white/10 shadow-soft space-y-6">
            <div class="flex items-center justify-between">
              <span class="px-3.5 py-1 rounded-full bg-forest-soft dark:bg-forest/30 text-forest dark:text-sage text-xs font-extrabold">Soal ${sess.currentIndex + 1} dari ${total}</span>
              <button onclick="toggleFlagQuestion('${q.id}')" class="btn-fx inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-bold ${isFlagged ? 'bg-amberaccent text-white' : 'bg-amberaccent-soft text-amber-800'}">${ICONS.flag} ${isFlagged ? 'Ditandai' : 'Tandai'}</button>
            </div>

            <div class="text-base sm:text-lg font-medium leading-relaxed">${esc(q.text)}</div>
            ${q.image ? `<img src="${q.image}" class="max-h-72 rounded-2xl border object-contain" />` : ''}

            <div class="space-y-2.5 pt-1">
              ${q.type === 'pg' ? q.options.slice(0, 4).map((o, oi) => {
                const active = ans === oi;
                return `
                <button onclick="setAnswer('${q.id}', ${oi})" class="btn-fx w-full text-left flex items-center gap-3.5 px-4 py-3.5 rounded-2xl border-2 ${active ? 'border-forest bg-forest-soft/70 dark:bg-forest/25 text-forest dark:text-sage font-bold' : 'border-slate-200/80 dark:border-white/10 hover:border-sage'}">
                  <span class="w-8 h-8 rounded-xl flex items-center justify-center text-xs font-extrabold shrink-0 ${active ? 'bg-forest text-white' : 'bg-warm dark:bg-white/10'}">${String.fromCharCode(65 + oi)}</span>
                  <span class="text-sm">${esc(o)}</span>
                </button>`;
              }).join('') : ''}

              ${q.type === 'multi' ? q.options.slice(0, 4).map((o, oi) => {
                const arr = Array.isArray(ans) ? ans : [];
                const active = arr.includes(oi);
                return `
                <button onclick="toggleMultiAnswer('${q.id}', ${oi})" class="btn-fx w-full text-left flex items-center gap-3.5 px-4 py-3.5 rounded-2xl border-2 ${active ? 'border-forest bg-forest-soft/70 text-forest font-bold' : 'border-slate-200/80 dark:border-white/10 hover:border-sage'}">
                  <span class="w-6 h-6 rounded-lg border-2 flex items-center justify-center text-xs font-extrabold ${active ? 'bg-forest border-forest text-white' : 'border-slate-300'}">${active ? '✓' : ''}</span>
                  <span class="text-sm">${String.fromCharCode(65 + oi)}. ${esc(o)}</span>
                </button>`;
              }).join('') : ''}

              ${q.type === 'tf' ? `
                <div class="grid grid-cols-2 gap-3">
                  <button onclick="setAnswer('${q.id}', true)" class="btn-fx py-4 rounded-2xl border-2 text-sm font-extrabold ${ans === true ? 'border-forest bg-forest text-white' : 'border-slate-200 dark:border-white/10'}">Benar</button>
                  <button onclick="setAnswer('${q.id}', false)" class="btn-fx py-4 rounded-2xl border-2 text-sm font-extrabold ${ans === false ? 'border-softred bg-softred text-white' : 'border-slate-200 dark:border-white/10'}">Salah</button>
                </div>` : ''}

              ${q.type === 'essay' ? `
                <textarea rows="5" oninput="setAnswer('${q.id}', this.value, true)" placeholder="Tuliskan jawabanmu di sini..." class="w-full px-4 py-3.5 rounded-2xl bg-warm dark:bg-black/20 border-2 border-slate-200 dark:border-white/10 focus:border-forest outline-none text-sm">${esc(ans || '')}</textarea>` : ''}
            </div>

            <div class="flex items-center justify-between pt-4 border-t border-slate-100 dark:border-white/10">
              <button onclick="jumpQuestion(${sess.currentIndex - 1})" ${sess.currentIndex === 0 ? 'disabled' : ''} class="btn-fx inline-flex items-center gap-1.5 px-4 py-2.5 rounded-2xl bg-warm dark:bg-white/5 text-xs font-bold disabled:opacity-40">${ICONS.arrowLeft} Sebelumnya</button>
              ${sess.currentIndex < total - 1
                ? `<button onclick="jumpQuestion(${sess.currentIndex + 1})" class="btn-fx inline-flex items-center gap-1.5 px-5 py-2.5 rounded-2xl bg-forest text-white text-xs font-bold">Berikutnya ${ICONS.arrowRight}</button>`
                : `<button onclick="confirmSubmitExam()" class="btn-fx px-6 py-2.5 rounded-2xl bg-emerald-600 text-white text-xs font-extrabold shadow-md">Kumpulkan</button>`}
            </div>
          </div>

          <!-- Navigasi Nomor Soal Ringkas di Bawah -->
          <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-4 border border-slate-200/70 dark:border-white/10 shadow-card flex flex-wrap items-center justify-between gap-3">
            <div class="flex flex-wrap gap-2">
              ${sess.questionOrder.map((id, idx) => {
                const v = sess.answers[id];
                const answered = v !== undefined && v !== null && v !== '' && !(Array.isArray(v) && v.length === 0);
                const flagged = !!sess.flagged[id];
                let cls = 'bg-slate-100 dark:bg-white/10 text-charcoal-muted';
                if (flagged) cls = 'bg-amberaccent text-white';
                else if (answered) cls = 'bg-emerald-600 text-white';
                return `<button onclick="jumpQuestion(${idx})" class="btn-fx w-9 h-9 rounded-xl font-extrabold text-xs ${cls} ${idx === sess.currentIndex ? 'ring-2 ring-offset-2 ring-forest' : ''}">${idx + 1}</button>`;
              }).join('')}
            </div>
            <button onclick="confirmSubmitExam()" class="btn-fx px-5 py-2.5 rounded-2xl bg-forest text-white text-xs font-extrabold ml-auto">Selesai & Kumpulkan</button>
          </div>
        </main>
      </div>`;
    }

    function setAnswer(qId, val, silent = false) { DB.activeExamSession.answers[qId] = val; saveDB(); if (!silent) render(); }
    function toggleMultiAnswer(qId, oi) {
      const curr = Array.isArray(DB.activeExamSession.answers[qId]) ? [...DB.activeExamSession.answers[qId]] : [];
      const i = curr.indexOf(oi); if (i >= 0) curr.splice(i, 1); else curr.push(oi);
      DB.activeExamSession.answers[qId] = curr; saveDB(); render();
    }
    function toggleFlagQuestion(qId) { DB.activeExamSession.flagged[qId] = !DB.activeExamSession.flagged[qId]; saveDB(); render(); }
    function jumpQuestion(idx) { DB.activeExamSession.currentIndex = Math.max(0, Math.min(DB.activeExamSession.questionOrder.length - 1, idx)); saveDB(); render(); }

    function confirmSubmitExam() {
      const sess = DB.activeExamSession;
      openModal(`
        <div class="p-6 text-center space-y-4">
          <h3 class="text-lg font-extrabold">Kumpulkan Ujian Sekarang?</h3>
          <p class="text-xs text-charcoal-muted">Setelah dikumpulkan, jawaban tidak dapat diubah lagi.</p>
          <div class="flex gap-2 justify-center pt-2">
            <button onclick="closeModal()" class="btn-fx px-5 py-2.5 rounded-2xl bg-slate-100 dark:bg-white/10 text-xs font-bold">Periksa Lagi</button>
            <button onclick="submitActiveExam('manual')" class="btn-fx px-6 py-2.5 rounded-2xl bg-forest text-white text-xs font-extrabold">Ya, Kumpulkan</button>
          </div>
        </div>`);
    }

    function submitActiveExam(reason = 'manual') {
      const sess = DB.activeExamSession;
      if (!sess) return;
      const ex = DB.exams.find(e => e.id === sess.examId);
      const score = calculateAttemptScore(ex, sess.answers, {});
      DB.attempts.push({
        id: uid('att'), examId: sess.examId, studentUserId: sess.studentUserId, studentName: sess.studentName,
        className: sess.className, attemptNumber: sess.attemptNumber,
        startedAt: new Date(sess.startedAtMs).toISOString(), submittedAt: new Date().toISOString(),
        durationUsedSec: Math.max(10, Math.floor((Date.now() - sess.startedAtMs) / 1000)),
        status: 'submitted', score, autoScore: score, essayGrades: {}, teacherComment: '',
        answers: sess.answers, flagged: sess.flagged, violations: sess.violations,
        violationReason: reason === 'cheating' ? 'Pelanggaran aktivitas di luar halaman ujian' : '',
      });
      DB.activeExamSession = null; saveDB(); stopExamMonitoring(); closeModal(); hideViolationOverlay();
      try { if (document.fullscreenElement && document.exitFullscreen) document.exitFullscreen().catch(() => {}); } catch (e) {}

      if (reason === 'cheating') {
        openModal(`
          <div class="p-7 text-center space-y-4">
            <div class="w-14 h-14 rounded-2xl bg-softred text-white flex items-center justify-center mx-auto">${ICONS.alert}</div>
            <h3 class="text-xl font-extrabold text-softred">Ujian Dikumpulkan Otomatis</h3>
            <p class="text-xs text-charcoal-muted">Terdeteksi aktivitas di luar halaman ujian melebihi batas yang ditentukan guru. Kejadian telah dicatat.</p>
            <button onclick="closeModal();navigate('hasil')" class="btn-fx px-6 py-2.5 rounded-2xl bg-forest text-white text-xs font-bold">Lihat Status</button>
          </div>`);
      } else {
        toast('Ujian berhasil dikumpulkan.', 'success');
      }
      currentView = 'hasil'; render();
    }

    function startExamTimerLoop() {
      clearInterval(examTimerInterval);
      examTimerInterval = setInterval(() => {
        const sess = DB.activeExamSession;
        if (!sess) { clearInterval(examTimerInterval); return; }
        const remainSec = Math.max(0, Math.floor((sess.endAtMs - Date.now()) / 1000));
        const badge = document.getElementById('exam-timer-badge');
        if (badge) {
          badge.textContent = `${String(Math.floor(remainSec / 60)).padStart(2, '0')}:${String(remainSec % 60).padStart(2, '0')}`;
          if (remainSec <= 600) badge.className = 'px-4 py-1.5 rounded-2xl font-extrabold text-sm tracking-wider bg-softred text-white timer-danger';
        }
        if (remainSec <= 600 && !examAlertFlags.m10) { examAlertFlags.m10 = true; toast('Waktu tersisa kurang dari 10 menit.', 'warn'); }
        if (remainSec <= 300 && !examAlertFlags.m5) { examAlertFlags.m5 = true; toast('Waktu tersisa 5 menit lagi.', 'danger'); }
        if (remainSec <= 60 && !examAlertFlags.m1) { examAlertFlags.m1 = true; toast('1 menit terakhir!', 'danger'); }
        if (remainSec <= 0) { clearInterval(examTimerInterval); submitActiveExam('timeout'); }
      }, 1000);
    }

    // OVERLAY PERINGATAN PELANGGARAN LAYAR PENUH (SANGAT JELAS)
    function showViolationOverlay(activityText, count, max) {
      const ov = document.getElementById('violation-overlay');
      ov.innerHTML = `
        <div class="bg-white dark:bg-[#1B2420] rounded-3xl p-7 sm:p-9 max-w-md w-full text-center space-y-5 shadow-2xl border-4 border-softred animate-fade-in">
          <div class="w-16 h-16 rounded-2xl bg-softred text-white flex items-center justify-center mx-auto">${ICONS.alert}</div>
          <div>
            <div class="text-xs font-extrabold uppercase tracking-widest text-softred">Peringatan Pengawasan (${count}/${max})</div>
            <h2 class="text-2xl font-extrabold text-charcoal dark:text-white mt-1">Aktivitas Terdeteksi!</h2>
          </div>
          <div class="p-4 rounded-2xl bg-softred-soft dark:bg-softred/15 text-softred text-sm font-bold">${esc(activityText)}</div>
          <p class="text-xs text-charcoal-muted leading-relaxed">Harap tetap berada di halaman ujian. Jika mencapai batas <b>${max} kali</b>, ujian akan dikumpulkan otomatis dan dilaporkan ke guru.</p>
          <button onclick="hideViolationOverlay()" class="btn-fx w-full py-3.5 rounded-2xl bg-softred hover:brightness-95 text-white font-extrabold text-sm">Saya Mengerti, Kembali ke Ujian</button>
        </div>`;
      ov.classList.remove('hidden');
      ov.classList.add('flex');
    }
    function hideViolationOverlay() {
      const ov = document.getElementById('violation-overlay');
      ov.classList.add('hidden');
      ov.classList.remove('flex');
    }

    let monitoringActive = false;
    function recordViolation(activityText) {
      const sess = DB.activeExamSession;
      if (!sess || !currentUser || currentUser.role !== 'student') return;
      const ex = DB.exams.find(e => e.id === sess.examId);
      if (!ex) return;
      sess.violations = (sess.violations || 0) + 1;
      const max = ex.maxViolations || 3;
      const willAuto = ex.antiCheatMode === 'autosubmit' && sess.violations >= max;

      DB.violations.unshift({
        id: uid('vio'), examId: ex.id, examTitle: ex.title, studentUserId: currentUser.userId,
        studentName: currentUser.name, className: currentUser.className, activity: activityText,
        time: new Date().toISOString(), count: sess.violations,
        submitStatus: willAuto ? 'Dikumpulkan Otomatis' : 'Dilanjutkan (Peringatan)', confirmed: false,
      });
      saveDB();

      if (willAuto) submitActiveExam('cheating');
      else showViolationOverlay(activityText, sess.violations, max);
    }

    function onVisibilityChange() { if (document.hidden && DB.activeExamSession) recordViolation('Berpindah tab atau meninggalkan halaman ujian'); }
    function onWindowBlur() { if (DB.activeExamSession) recordViolation('Jendela browser kehilangan fokus'); }
    function onFullscreenChange() { if (!document.fullscreenElement && DB.activeExamSession) recordViolation('Keluar dari mode layar penuh'); }
    function onContextMenu(e) { if (DB.activeExamSession) { e.preventDefault(); recordViolation('Membuka klik kanan selama ujian'); } }
    function onCopyAttempt(e) { if (DB.activeExamSession) { e.preventDefault(); recordViolation('Mencoba menyalin teks soal'); } }

    function startExamMonitoring() {
      if (monitoringActive) return;
      monitoringActive = true;
      document.addEventListener('visibilitychange', onVisibilityChange);
      window.addEventListener('blur', onWindowBlur);
      document.addEventListener('fullscreenchange', onFullscreenChange);
      document.addEventListener('contextmenu', onContextMenu);
      document.addEventListener('copy', onCopyAttempt);
    }
    function stopExamMonitoring() {
      if (!monitoringActive) return;
      monitoringActive = false;
      clearInterval(examTimerInterval);
      document.removeEventListener('visibilitychange', onVisibilityChange);
      window.removeEventListener('blur', onWindowBlur);
      document.removeEventListener('fullscreenchange', onFullscreenChange);
      document.removeEventListener('contextmenu', onContextMenu);
      document.removeEventListener('copy', onCopyAttempt);
    }

    /* =====================================================================
       5. CHARTS (Chart.js)
       ===================================================================== */
    function renderActiveCharts() {
      const isDark = document.documentElement.classList.contains('dark');
      const gridColor = isDark ? 'rgba(255,255,255,0.08)' : 'rgba(37,43,40,0.07)';
      const tickColor = isDark ? '#cbd5e1' : '#5C6660';

      const tTrend = document.getElementById('teacherTrendChart');
      if (tTrend) {
        chartInstances.tTrend = new Chart(tTrend, {
          type: 'line',
          data: {
            labels: ['Ujian 1', 'Ujian 2', 'Ujian 3', 'Terkini'],
            datasets: [{ label: 'Rata-rata', data: [74, 79, 83, DB.attempts.length ? Math.round(DB.attempts.reduce((a, b) => a + b.score, 0) / DB.attempts.length) : 85], borderColor: '#245C4A', backgroundColor: 'rgba(168,199,181,0.3)', fill: true, tension: 0.4, borderWidth: 3 }]
          },
          options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { display: false } }, scales: { y: { min: 50, max: 100, grid: { color: gridColor }, ticks: { color: tickColor } }, x: { grid: { display: false }, ticks: { color: tickColor } } } }
        });
      }
      const tBar = document.getElementById('teacherBarChart');
      if (tBar) {
        chartInstances.tBar = new Chart(tBar, {
          type: 'bar',
          data: { labels: DB.attempts.map(a => a.studentName), datasets: [{ data: DB.attempts.map(a => a.score), backgroundColor: '#245C4A', borderRadius: 10 }] },
          options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { display: false } }, scales: { y: { min: 0, max: 100, grid: { color: gridColor }, ticks: { color: tickColor } }, x: { grid: { display: false }, ticks: { color: tickColor } } } }
        });
      }
      const sProg = document.getElementById('studentProgressChart');
      if (sProg) {
        const my = DB.attempts.filter(a => a.studentUserId === currentUser.userId);
        chartInstances.sProg = new Chart(sProg, {
          type: 'line',
          data: { labels: my.length ? my.map((_, i) => `Ujian ${i + 1}`) : ['Belum Ada Data'], datasets: [{ data: my.length ? my.map(a => a.score) : [0], borderColor: '#E9A45B', backgroundColor: 'rgba(233,164,91,0.2)', fill: true, tension: 0.38, borderWidth: 3 }] },
          options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { display: false } }, scales: { y: { min: 0, max: 100, grid: { color: gridColor }, ticks: { color: tickColor } }, x: { grid: { display: false }, ticks: { color: tickColor } } } }
        });
      }
    }

    window.addEventListener('DOMContentLoaded', async () => {
      await initDB();
      render();
      codeRefreshInterval = setInterval(() => {
        if (currentUser && currentUser.role === 'teacher' && (currentView === 'beranda' || currentView === 'jadwal')) {
          refreshExpiredAccessCodes();
          render();
        }
      }, 30000);
    });
  </script>
</body>
</html>
```
