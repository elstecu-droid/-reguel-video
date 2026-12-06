# -reguel-video
// Perjalanan Reguel Marbun: video 120 detik (Bagian 1 + Bagian 2) dalam SATU file.
// Bagian 1 (suara Zorin)  : scene-01 .. scene-04, detik 0-60
// Bagian 2 (suara Roger)  : scene-05 .. scene-11, detik 60-120
//
// public/
// ├── audio/scene-01.mp3 ... scene-11.mp3 (+ durations.json)
// └── music.mp3

// ===================== DATA BAGIAN 1 =====================
const part1 = {
  id: "reguel-bagian-1",
  title: "Siapa aku dan apa yang kuhadapi?",
  width: 1920,
  height: 1080,
  fps: 30,
  durationInSeconds: 60,
  palette: {
    light: "#FFB347", // cahaya ember hangat
    dark: "#14110F",  // bayangan gelap
    text: "#F5E6C8",  // teks krem
  },
  style: "2D minimalis, cahaya ember hangat melawan bayangan gelap",
  voiceOver: {
    provider: "ElevenLabs",
    model: "Multilingual V2",
    settings: { stability: 0.5, similarity: 0.75, style: 0.25, speakerBoost: true },
    tone: "tenang dan hangat",
    note: "Pakai suara yang sama dengan Bagian 2. Generate per adegan.",
  },
  music: {
    description: "Piano ambient lembut + pad hangat",
    volumeDb: -18, // di bawah suara
    startAt: 0,
    endAt: 60,
  },
  scenes: [
    {
      id: "scene-01",
      name: "Pembuka: Ruangan gelap",
      start: 0,
      end: 8,
      visual: "Ruangan gelap, hanya cahaya lampu meja yang menyala perlahan.",
      voiceOver: "Setiap perjalanan besar dimulai dari ruangan yang sunyi.",
      captions: [],
      sfx: [{ at: 0, name: "jeda napas" }],
    },
    {
      id: "scene-02",
      name: "Perkenalan diri",
      start: 8,
      end: 22,
      visual:
        "Reguel berbalik. Separuh wajah disapu cahaya lampu, separuh gelap. Siluet rak buku dan tabung reaksi di latar.",
      voiceOver:
        "Halo, namaku Reguel Marbun. Aku seorang mahasiswa teknik kimia. Setiap hari, aku belajar bagaimana mengubah bahan mentah menjadi sesuatu yang berguna.",
      captions: [{ at: 9, until: 21, text: "Reguel Marbun", position: "lower-third" }],
      sfx: [],
    },
    {
      id: "scene-03",
      name: "Dunia Teknik Kimia",
      start: 22,
      end: 38,
      visual:
        "Dinding gelap terbuka menjadi panel ikon yang menyala satu per satu dengan cahaya ember: tetes air, bohlam, kapsul obat, kilang kecil. Reguel menatapnya, rim light hangat di profil wajah.",
      icons: [
        { name: "tetes air", at: 24 },
        { name: "bohlam", at: 27 },
        { name: "kapsul obat", at: 32 },
        { name: "kilang kecil", at: 35 },
      ],
      voiceOver:
        "Dari air bersih, energi, sampai obat-obatan, semuanya lahir dari proses kimia. Dan aku ingin menjadi bagian dari itu.",
      captions: [],
      sfx: [{ at: 32, name: "kapsul" }],
    },
    {
      id: "scene-04",
      name: "Tantangan dan pengantar ke Bagian 2",
      start: 38,
      end: 60,
      visual:
        "Ikon padam. Reguel berdiri sendirian dengan lingkaran ember kecil di kakinya. Di depannya jalan berupa garis cahaya tipis yang hilang ke kegelapan. Ia mengangkat buku catatan, halamannya menyala ember. Fade ke gelap.",
      voiceOver:
        "Tapi aku sadar, nilai saja tidak cukup. Dunia kerja menuntut lebih dari sekadar lulus. Karena itu, aku menyusun sebuah rencana. Rencana yang akan kuceritakan di bagian berikutnya.",
      captions: [{ at: 55, until: 60, text: "Bagian 1. Lanjut ke rencanaku.", position: "center" }],
      fadeOutAt: 55,
      sfx: [],
    },
  ],
};

// ===================== DATA BAGIAN 2 =====================
const part2 = {
  id: "reguel-bagian-2",
  title: "Rencanaku",
  width: 1920,
  height: 1080,
  fps: 30,
  durationInSeconds: 60,
  palette: {
    light: "#FFB347", // cahaya amber hangat
    dark: "#14110F",  // bayangan gelap
    text: "#F5E6C8",  // teks krem
    accent: "#2A9D8F", // tosca, dipakai hemat (scene 03)
  },
  style: "2D minimalis, cahaya amber hangat melawan bayangan gelap",
  voiceOver: {
    provider: "ElevenLabs",
    model: "Multilingual V2",
    settings: { stability: 0.5, similarity: 0.75, style: 0.25, speakerBoost: true },
    tone: "tenang dan penuh tekad",
    note: "Pakai suara yang sama dengan Bagian 1. Generate per adegan.",
  },
  music: {
    description: "Piano ambient + pad hangat",
    volumeDb: -18, // di bawah suara
    peakAt: 46,
    startAt: 0,
    endAt: 60,
  },
  scenes: [
    {
      id: "scene-01",
      name: "Pembuka lanjutan",
      start: 0,
      end: 5,
      visual:
        "Dari ruang gelap akhir Bagian 1, Reguel memegang buku catatan bercahaya amber. Halaman terbuka, empat garis cahaya tipis muncul: empat tahap.",
      voiceOver: "Inilah rencanaku.",
      captions: [],
      sfx: [{ at: 0, name: "piano resolve pelan" }, { at: 3, name: "empat kali cepat" }],
    },
    {
      id: "scene-02",
      name: "Tahap 1: Fondasi akademik",
      start: 5,
      end: 15,
      visual:
        "Angka 01 garis amber. Tumpukan buku tersusun menjadi fondasi bangunan, tiap buku menyala hangat. Reguel menulis rumus di papan.",
      stage: 1,
      voiceOver: "Satu. Kuatkan fondasi akademik. Pahami dasarnya, jangan hanya menghafal rumus.",
      captions: [{ at: 5.5, until: 14.5, text: "01  Fondasi Akademik", position: "lower-third" }],
      sfx: [{ at: 7, name: "buku tumpuk kayu x3" }],
    },
    {
      id: "scene-03",
      name: "Tahap 2: Keterampilan teknis",
      start: 15,
      end: 25,
      visual:
        "Angka 02. Layar laptop memancarkan cahaya hangat ke wajah Reguel. Di layar: diagram alir sederhana dan grafik tumbuh dengan aksen tosca hemat. Ikon helm keselamatan menyala sebentar.",
      stage: 2,
      voiceOver:
        "Dua. Asah keterampilan teknis. Simulasi proses, analisis data, dan keselamatan kerja.",
      captions: [{ at: 15.5, until: 24.5, text: "02  Keterampilan Teknis", position: "lower-third" }],
      sfx: [{ at: 19, name: "ketukan keyboard" }, { at: 26 - 0.5, name: "grafik naik" }],
    },
    {
      id: "scene-04",
      name: "Tahap 3: Pengalaman",
      start: 25,
      end: 36,
      visual:
        "Angka 03. Siluet Reguel menjadi lingkaran teman sebaya dengan rim light amber. Papan proyek bercahaya di tengah. Transisi ke lorong pipa pabrik kecil, Reguel berhelm dan berjas lab.",
      stage: 3,
      voiceOver:
        "Tiga. Bangun pengalaman. Organisasi, proyek, dan kerja praktik agar aku terbiasa memimpin dan bekerja dalam tim.",
      captions: [{ at: 25.5, until: 35.5, text: "03  Pengalaman", position: "lower-third" }],
      sfx: [],
    },
    {
      id: "scene-05",
      name: "Tahap 4: Menuju karier",
      start: 36,
      end: 46,
      visual:
        "Angka 04. Dokumen CV menyala, garis teks tersusun rapi. Titik cahaya terhubung menjadi jaringan, lalu bola dunia berputar pelan dengan cahaya hangat di satu sisi. Ruangan mulai terang, bayangan mundur.",
      stage: 4,
      voiceOver:
        "Empat. Siapkan diri menuju karier. Rapikan CV, perluas relasi, dan terus belajar bahasa Inggris.",
      captions: [{ at: 36.5, until: 45.5, text: "04  Menuju Karier", position: "lower-third" }],
      sfx: [],
    },
    {
      id: "scene-06",
      name: "Visi masa depan",
      start: 46,
      end: 55,
      visual:
        "Lonjakan cahaya: matahari terbit amber di balik siluet kilang modern yang bersih. Reguel dewasa berjas dan berhelm putih krem berdiri di platform, bayangan panjangnya jatuh ke arah kegelapan yang tertinggal.",
      voiceOver: "Suatu hari nanti, aku ingin menjadi insinyur yang membawa perubahan.",
      captions: [],
      sfx: [{ at: 46, name: "puncak musik" }],
    },
    {
      id: "scene-07",
      name: "Penutup",
      start: 55,
      end: 60,
      visual:
        "Kembali ke meja belajar Bagian 1, kini lebih terang. Reguel menutup buku dan tersenyum kecil. Lampu mengecil jadi satu titik amber, fade ke hitam.",
      voiceOver: "Aku Reguel Marbun. Perjalananku baru dimulai.",
      captions: [
        { at: 56, until: 60, text: "Reguel Marbun", position: "center" },
        { at: 57.5, until: 60, text: "Perjalananku baru dimulai.", position: "center-low" },
      ],
      fadeOutAt: 57,
      sfx: [],
    },
  ],
};

// ===================== GABUNGAN =====================
const pad = (n) => String(n).padStart(2, "0");
const OFFSET = part1.durationInSeconds; // 60 dtk
const shift = (arr = []) =>
  arr.map((x) => ({ ...x, at: x.at + OFFSET, ...(x.until !== undefined && { until: x.until + OFFSET }) }));

const scenes1 = part1.scenes.map((s) => ({ ...s, part: 1 }));
const scenes2 = part2.scenes.map((s, i) => ({
  ...s,
  part: 2,
  id: `scene-${pad(part1.scenes.length + i + 1)}`,
  start: s.start + OFFSET,
  end: s.end + OFFSET,
  captions: shift(s.captions),
  sfx: shift(s.sfx),
  ...(s.icons && { icons: shift(s.icons) }),
  ...(s.fadeOutAt !== undefined && { fadeOutAt: s.fadeOutAt + OFFSET }),
}));

export const composition = {
  id: "reguel-full",
  title: "Perjalanan Reguel Marbun",
  width: part1.width,
  height: part1.height,
  fps: part1.fps,
  durationInSeconds: part1.durationInSeconds + part2.durationInSeconds,
  palette: { ...part1.palette, ...part2.palette },
  style: part1.style,
  voiceOver: {
    provider: "ElevenLabs",
    parts: { 1: { voice: "Zorin" }, 2: { voice: "Roger" } },
    settings: part1.voiceOver.settings,
  },
  music: {
    description: part1.music.description,
    src: "music.mp3",
    volumeDb: -18,
    startAt: 0,
    endAt: part1.durationInSeconds + part2.durationInSeconds,
    peakAt: OFFSET + part2.music.peakAt,
    loop: true,
  },
  scenes: [...scenes1, ...scenes2],
};

// Teks bersih untuk ElevenLabs
export const cleanVoiceOverText = {
  part1: scenes1.map((s) => s.voiceOver).join("\n"),
  part2: scenes2.map((s) => s.voiceOver).join("\n"),
};

// Tempelkan info audio per scene (durations dari public/audio/durations.json)
export function withAudio(comp = composition, durations = {}) {
  return {
    ...comp,
    scenes: comp.scenes.map((s) => {
      const duration = durations[s.id] ?? null;
      return {
        ...s,
        audio: {
          src: `audio/${s.id}.mp3`,
          startAt: s.start,
          duration,
          overflows: duration !== null && duration > s.end - s.start,
        },
      };
    }),
  };
}

export const checkAudioFit = (video) =>
  video.scenes
    .filter((s) => s.audio?.overflows)
    .map((s) => `${s.id}: suara ${s.audio.duration} dtk > scene ${s.end - s.start} dtk`);

// ===================== RENDERER PRATINJAU (canvas) =====================
const hexA = (hex, alpha) => {
  const n = parseInt(hex.slice(1), 16);
  return `rgba(${(n >> 16) & 255}, ${(n >> 8) & 255}, ${n & 255}, ${alpha})`;
};

export function renderFrame(ctx, t) {
  const { width, height, palette, scenes, durationInSeconds } = composition;
  const scene = scenes.find((s) => t >= s.start && t < s.end) ?? scenes[scenes.length - 1];
  const local = t >= OFFSET ? t - OFFSET : t; // waktu dalam bagiannya

  ctx.fillStyle = palette.dark;
  ctx.fillRect(0, 0, width, height);

  // cahaya amber: menguat seiring perjalanan
  const glow = scene.part === 1 ? 0.4 + 0.4 * Math.min(1, local / 38) : 0.5 + 0.5 * Math.min(1, local / 46);
  const g = ctx.createRadialGradient(width * 0.5, height * 0.6, 20, width * 0.5, height * 0.6, 300 + 600 * glow);
  g.addColorStop(0, hexA(palette.light, 0.55 * glow));
  g.addColorStop(1, hexA(palette.light, 0));
  ctx.fillStyle = g;
  ctx.fillRect(0, 0, width, height);

  // ikon (scene 03)
  (scene.icons ?? []).forEach((icon, i) => {
    if (t < icon.at) return;
    const x = width * 0.55 + (i % 2) * 260;
    const y = height * 0.35 + Math.floor(i / 2) * 260;
    ctx.fillStyle = hexA(palette.light, 0.9);
    ctx.beginPath();
    ctx.arc(x, y, 60, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = palette.dark;
    ctx.font = "24px sans-serif";
    ctx.textAlign = "center";
    ctx.fillText(icon.name, x, y + 8);
  });

  // empat garis tahap (Bagian 2)
  if (scene.stage !== undefined || (scene.part === 2 && t >= 63)) {
    for (let i = 1; i <= 4; i++) {
      const lit = i <= (scene.stage ?? 0);
      ctx.strokeStyle = hexA(i === 2 && scene.stage === 2 ? palette.accent : palette.light, lit ? 0.9 : 0.25);
      ctx.lineWidth = 4;
      const y = height * 0.2 + i * 40;
      ctx.beginPath();
      ctx.moveTo(width * 0.35, y);
      ctx.lineTo(width * 0.65, y);
      ctx.stroke();
    }
  }

  // caption
  scene.captions.forEach((c) => {
    if (t < c.at || t > c.until) return;
    ctx.fillStyle = palette.text;
    ctx.font = "300 56px sans-serif";
    const centered = c.position.startsWith("center");
    ctx.textAlign = centered ? "center" : "left";
    const x = centered ? width / 2 : 160;
    const y = c.position === "center" ? height / 2 : c.position === "center-low" ? height / 2 + 90 : height - 180;
    ctx.fillText(c.text, x, y);
  });

  // fade out di akhir tiap bagian
  if (scene.fadeOutAt !== undefined && t > scene.fadeOutAt) {
    const end = scene.part === 1 ? OFFSET : durationInSeconds;
    ctx.fillStyle = hexA(palette.dark, Math.min(1, (t - scene.fadeOutAt) / (end - scene.fadeOutAt)));
    ctx.fillRect(0, 0, width, height);
  }
}

export default composition;
