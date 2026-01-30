<script setup>
const selectedProject = ref(null);
const showAll = ref(false);
const isScrolled = ref(false);

const projects = ref([
  {
    title: "BMKG Dashboard Signature",
    category: "Government Project",
    image:
      "https://images.unsplash.com/photo-1590055531615-f16d36fed805?q=80&w=1000&auto=format&fit=crop",
    description:
      "Platform visualisasi data cuaca real-time menggunakan Vue.js, Nuxt.js, dan Leaflet.js untuk monitoring kondisi cuaca strategis di Indonesia.",
  },
  {
    title: "OSS RBA (Online Single Submission)",
    category: "Government Project",
    image:
      "https://images.unsplash.com/photo-1450101499163-c8848c66ca85?q=80&w=1000&auto=format&fit=crop",
    description:
      "Sistem perizinan berusaha berbasis risiko yang membantu pelaku usaha mendapatkan NIB secara online. Dibangun dengan Vue.js and Vuetify.",
  },
  {
    title: "Adira Finance Admin Dashboard",
    category: "Internal Corporate App",
    image:
      "https://images.unsplash.com/photo-1551288049-bebda4e38f71?q=80&w=1000&auto=format&fit=crop",
    description:
      "Dashboard internal untuk manajemen administrasi perusahaan finance, fokus pada fungsionalitas dan efisiensi alur kerja.",
  },
  {
    title: "Telkomsel PDAM System",
    category: "Internal Project",
    image:
      "https://images.unsplash.com/photo-1581092921461-7d65507b3594?q=80&w=1000&auto=format&fit=crop",
    description:
      "Pengembangan interface sistem manajemen PDAM menggunakan Vue.js dan Outsystems untuk efisiensi operasional.",
  },
  {
    title: "Personal Kanban System",
    category: "Personal Project",
    image:
      "https://images.unsplash.com/photo-1586281380117-5a60ae2050cc?q=80&w=1000&auto=format&fit=crop",
    description:
      "Aplikasi manajemen tugas grup untuk meningkatkan produktivitas tim, menggunakan Vue.js dan Firebase.",
  },
]);

const skills = [
  {
    title: "Vue & Nuxt Specialist",
    desc: "Fokus utama saya adalah membangun aplikasi web modern menggunakan ekosistem Vue.js selama 4 tahun terakhir.",
  },
  {
    title: "JavaScript Ecosystem",
    desc: "Berpengalaman mengolah data dan logika kompleks dengan JavaScript murni maupun framework.",
  },
  {
    title: "Tailwind & UI Design",
    desc: "Mampu menerjemahkan desain teknis menjadi antarmuka yang bersih, responsif, dan nyaman digunakan.",
  },
  {
    title: "Integration & API",
    desc: "Terbiasa menghubungkan frontend dengan sistem backend yang kompleks seperti proyek OSS dan BMKG.",
  },
];

// Methods
const scrollTo = (id) => {
  const el = document.getElementById(id);
  if (el) el.scrollIntoView({ behavior: "smooth" });
};

const openProject = (project) => {
  selectedProject.value = project;
  if (process.client) document.body.style.overflow = "hidden";
};

const closeProject = () => {
  selectedProject.value = null;
  if (process.client) document.body.style.overflow = "";
};

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50;
};

// Lifecycle
onMounted(() => {
  window.addEventListener("scroll", handleScroll);
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add("active");
        }
      });
    },
    { threshold: 0.1 },
  );
  document.querySelectorAll(".reveal").forEach((el) => observer.observe(el));
});

onUnmounted(() => {
  if (process.client) window.removeEventListener("scroll", handleScroll);
});

useHead({
  title: "Kisra H. Kapoh | Frontend Developer",
  meta: [
    {
      name: "description",
      content:
        "Portfolio Kisra Harni Kapoh, Frontend Developer dengan 4 tahun pengalaman.",
    },
  ],
});
</script>

<template>
  <div
    class="font-sans antialiased bg-[#f5f5f3] text-[#000000] overflow-x-hidden"
  >
    <!-- Navbar -->
    <nav
      :class="[
        'fixed top-0 w-full z-50 flex items-center transition-all duration-700',
        isScrolled
          ? 'nav-scrolled bg-white/90 backdrop-blur-md border-b border-[#1e3a8a]/20'
          : 'h-24 px-6 md:px-12',
      ]"
    >
      <div
        class="max-w-[1400px] mx-auto w-full flex items-center justify-between"
      >
        <a
          href="#"
          class="font-black text-2xl tracking-tighter uppercase text-[#000000]"
          >Kisra.</a
        >
        <div
          class="flex gap-8 items-center text-[10px] font-bold uppercase tracking-widest"
        >
          <button
            @click="scrollTo('home')"
            class="hover:opacity-50 transition-opacity"
          >
            Utama
          </button>
          <button
            @click="scrollTo('projects')"
            class="hover:opacity-50 transition-opacity"
          >
            Portofolio
          </button>
          <button
            @click="scrollTo('about')"
            class="hover:opacity-50 transition-opacity"
          >
            Profil
          </button>
          <div
            class="bg-[#000000] text-white px-6 py-2.5 rounded-full cursor-pointer hover:bg-opacity-80 transition-all transform hover:-translate-y-0.5 shadow-lg"
          >
            Menu
          </div>
        </div>
      </div>
    </nav>

    <!-- 1. Hero Section (Utama) -->
    <main class="max-w-[1400px] mx-auto px-6 md:px-12 pt-40">
      <section
        id="home"
        class="mb-20 min-h-[75vh] flex flex-col justify-center relative reveal"
      >
        <h1
          class="text-6xl md:text-8xl lg:text-[11rem] font-black leading-[0.85] tracking-tighter mb-12 text-[#000000] animate-slide-up"
        >
          Frontend<br />Developer
        </h1>
        <div
          class="flex flex-col md:flex-row justify-between items-end gap-8 overflow-hidden"
        >
          <p
            class="text-sm md:text-base font-bold text-[#000000]/60 uppercase tracking-widest animate-fade-in"
          >
            (Jakarta, Indonesia)
          </p>
          <button
            @click="scrollTo('projects')"
            class="flex items-center gap-4 group text-[11px] font-black uppercase tracking-[0.3em] hover:text-[#000000]/50 transition-colors"
          >
            <span class="inline-block animate-bounce-slow">↘ PORTFOLIO</span>
          </button>
        </div>

        <!-- Garis Navy Tebal -->
        <div
          class="w-full h-[2px] bg-[#1e3a8a] mt-12 mb-12 transform scale-x-0 animate-expand-line origin-left"
        ></div>

        <div
          class="w-full h-[400px] md:h-[650px] bg-gray-200 overflow-hidden relative shadow-2xl group"
        >
          <img
            src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?q=80&w=2000&auto=format&fit=crop"
            alt="Workspace"
            class="w-full h-full object-cover grayscale brightness-90 transition-all duration-1000 group-hover:scale-105 group-hover:grayscale-0"
          />
          <div
            class="absolute inset-0 bg-[#1e3a8a]/5 group-hover:bg-transparent transition-colors"
          ></div>
        </div>
      </section>

      <!-- 2. Marquee / Teks Berjalan -->
      <section
        class="py-12 overflow-hidden bg-black text-[#f5f5f3] -mx-6 md:-mx-12 mb-24 rotate-[-1deg] hover:rotate-0 transition-transform duration-700"
      >
        <div class="marquee-container flex whitespace-nowrap">
          <div
            class="marquee-content flex gap-12 py-4 text-7xl md:text-[10rem] font-black uppercase italic tracking-tighter"
          >
            <span>Portfolio •</span>
            <span>Portfolio •</span>
            <span>Portfolio •</span>
            <span>Portfolio •</span>
          </div>
          <div
            class="marquee-content flex gap-12 py-4 text-7xl md:text-[10rem] font-black uppercase italic tracking-tighter"
          >
            <span>Portfolio •</span>
            <span>Portfolio •</span>
            <span>Portfolio •</span>
            <span>Portfolio •</span>
          </div>
        </div>
      </section>

      <!-- 3. Projects Section (Portofolio) -->
      <section id="projects" class="reveal py-12">
        <div
          class="flex justify-between items-end mb-20 border-b-[3px] border-[#1e3a8a] pb-10"
        >
          <h2
            class="text-[11px] font-black uppercase tracking-[0.4em] text-[#000000]/40"
          >
            (Selected Works)
          </h2>
          <span
            class="text-5xl font-black tracking-tighter italic text-[#000000]"
            >PROJECTS</span
          >
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-x-16 gap-y-32">
          <div
            v-for="(project, index) in showAll
              ? projects
              : projects.slice(0, 4)"
            :key="index"
            class="group cursor-pointer relative"
            @click="openProject(project)"
          >
            <div
              class="aspect-[16/10] bg-gray-200 overflow-hidden mb-10 shadow-xl border border-[#000000]/5 transform transition-transform duration-700 group-hover:-translate-y-4"
            >
              <img
                :src="project.image"
                :alt="project.title"
                class="w-full h-full object-cover transition-all duration-1000 group-hover:scale-110 grayscale group-hover:grayscale-0"
              />
            </div>
            <div
              class="flex justify-between items-start border-b-2 border-[#1e3a8a]/20 pb-6 group-hover:border-[#1e3a8a] transition-colors"
            >
              <div>
                <h3
                  class="text-3xl font-black mb-2 tracking-tighter uppercase text-[#000000]"
                >
                  {{ project.title }}
                </h3>
                <p
                  class="text-[10px] font-bold text-[#000000]/50 uppercase tracking-[0.3em]"
                >
                  {{ project.category }}
                </p>
              </div>
              <div
                class="w-12 h-12 border-2 border-[#000000] rounded-full flex items-center justify-center transition-all group-hover:bg-[#000000] group-hover:text-white"
              >
                <span
                  class="text-xl transform group-hover:rotate-45 transition-transform"
                  >↗</span
                >
              </div>
            </div>
          </div>
        </div>

        <div v-if="!showAll" class="mt-32 flex justify-center">
          <button
            @click="showAll = true"
            class="px-16 py-5 border-4 border-[#000000] rounded-full text-[12px] font-black uppercase tracking-[0.3em] hover:bg-[#000000] hover:text-white transition-all transform hover:scale-105 active:scale-95 shadow-xl"
          >
            ALL PROJECTS
          </button>
        </div>
      </section>

      <!-- 4. Keahlian Section -->
      <section class="reveal py-24 border-t-[3px] border-[#1e3a8a]">
        <div class="flex justify-between items-start mb-20">
          <p
            class="text-[11px] font-black uppercase tracking-[0.3em] text-[#000000]/40"
          >
            (Spesialisasi)
          </p>
          <span class="text-4xl font-black italic">What I Bring</span>
        </div>
        <div
          class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-0 border border-[#000000]/10 rounded-xl overflow-hidden bg-white/30 backdrop-blur-sm"
        >
          <div
            v-for="(skill, i) in skills"
            :key="i"
            class="p-10 border border-[#000000]/5 hover:bg-white transition-all duration-500 min-h-[320px] flex flex-col justify-between group"
          >
            <h3
              class="text-2xl font-black tracking-tighter text-[#000000] group-hover:translate-x-2 transition-transform"
            >
              {{ skill.title }}
            </h3>
            <p class="text-sm text-[#000000]/70 leading-relaxed font-medium">
              {{ skill.desc }}
            </p>
          </div>
        </div>
      </section>

      <!-- 5. Profile Section (About Me) -->
      <section
        id="about"
        class="reveal py-32 border-t-[3px] border-[#1e3a8a] mb-20"
      >
        <div class="grid lg:grid-cols-3 gap-20">
          <div class="lg:col-span-2">
            <h2
              class="text-5xl md:text-8xl font-black leading-[0.9] tracking-tighter uppercase text-[#000000]"
            >
              Mendesain<br />Masa Depan<br />Melalui Baris Kode.
            </h2>
          </div>
          <div
            class="flex flex-col justify-between border-l-2 border-[#000000]/20 pl-10 lg:pl-16"
          >
            <div>
              <p
                class="text-[11px] font-black uppercase tracking-[0.4em] text-[#000000]/40 mb-10"
              >
                (Profile / Bio)
              </p>
              <p
                class="text-xl text-[#000000] leading-relaxed mb-12 font-medium italic"
              >
                "Halo, saya Kisra Harni Kapoh. Saya bukan sekadar pengembang,
                saya adalah pemecah masalah digital yang percaya bahwa performa
                tinggi harus sejalan dengan desain yang memikat."
              </p>
              <p class="text-base text-[#000000]/80 leading-relaxed mb-10">
                Dengan pengalaman 4 tahun di ekosistem Vue.js, saya telah
                membantu instansi pemerintah dan korporasi besar mendigitalkan
                proses kompleks menjadi pengalaman pengguna yang mulus.
              </p>
            </div>

            <div class="space-y-8 pt-10 border-t border-[#000000]/10">
              <div class="flex flex-col gap-2">
                <span
                  class="text-[10px] font-black uppercase tracking-widest text-[#000000]/40"
                  >Korespondensi</span
                >
                <a
                  href="mailto:kisrakap@gmail.com"
                  class="text-xl font-black hover:opacity-50 transition-opacity decoration-2 underline-offset-4 underline"
                  >kisrakap@gmail.com</a
                >
              </div>
              <div class="flex flex-col gap-2">
                <span
                  class="text-[10px] font-black uppercase tracking-widest text-[#000000]/40"
                  >Markas Besar</span
                >
                <span class="text-lg font-bold">Jakarta Selatan, ID</span>
              </div>
              <div class="flex gap-6 pt-6">
                <a
                  href="https://github.com/kisrakap"
                  target="_blank"
                  class="w-14 h-14 border-2 border-[#000000] rounded-full flex items-center justify-center hover:bg-[#000000] hover:text-white transition-all text-sm font-black uppercase transform hover:rotate-12"
                  >GH</a
                >
                <div
                  class="w-14 h-14 border-2 border-[#000000] rounded-full flex items-center justify-center hover:bg-[#000000] hover:text-white transition-all text-sm font-black uppercase transform hover:rotate-12"
                >
                  <a
                    href="https://www.linkedin.com/in/kisrakap/?originalSubdomain=id"
                    target="_blank"
                    class="w-14 h-14 border-2 border-[#000000] rounded-full flex items-center justify-center hover:bg-[#000000] hover:text-white transition-all text-sm font-black uppercase transform hover:rotate-12"
                    >LN</a
                  >
                </div>
                <div
                  class="w-14 h-14 border-2 border-[#000000] rounded-full flex items-center justify-center hover:bg-[#000000] hover:text-white transition-all text-sm font-black uppercase transform hover:rotate-12"
                >
                  <a
                    href="https://www.instagram.com/kisrakap"
                    target="_blank"
                    class="w-14 h-14 border-2 border-[#000000] rounded-full flex items-center justify-center hover:bg-[#000000] hover:text-white transition-all text-sm font-black uppercase transform hover:rotate-12"
                    >IG</a
                  >
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer
      class="bg-[#000000] text-[#f5f5f3] pt-40 pb-16 px-6 md:px-12 relative overflow-hidden border-t-[3px] border-[#1e3a8a]"
    >
      <div
        class="absolute top-0 right-0 opacity-10 pointer-events-none translate-x-1/4 -translate-y-1/4"
      >
        <span class="text-[30rem] font-black italic">KISRA.</span>
      </div>
      <div class="max-w-[1400px] mx-auto relative z-10">
        <div class="grid md:grid-cols-2 gap-20 mb-40 items-end">
          <h2
            class="text-6xl md:text-[10rem] font-black tracking-tighter leading-[0.75] italic uppercase"
          >
            Siap Menuju<br />Level Baru?
          </h2>
          <div class="flex flex-col items-end">
            <a
              href="mailto:kisrakap@gmail.com"
              class="text-3xl md:text-6xl font-bold border-b-4 border-white/20 hover:border-white transition-all pb-4 mb-10 text-right"
              >Mulai Diskusi.</a
            >
            <div
              class="flex gap-10 text-[11px] font-black uppercase tracking-widest"
            >
              <a
                href="https://www.linkedin.com/in/kisrakap/?originalSubdomain=id"
                target="_blank"
                class="hover:opacity-60 transition-opacity"
                >LinkedIn</a
              >
              <a
                href="https://github.com/kisrakap"
                target="_blank"
                class="hover:opacity-60 transition-opacity"
                >GitHub</a
              >
              <a href="" class="hover:opacity-60 transition-opacity"
                >Resume PDF</a
              >
            </div>
          </div>
        </div>
        <div
          class="flex justify-between items-center pt-10 border-t border-white/10 text-[10px] font-black uppercase tracking-[0.4em] opacity-40"
        >
          <p>© 2026 Kisra Harni Kapoh — Dirancang untuk Keunggulan</p>
          <p>Dibuat dengan Vue.js & Nuxt</p>
        </div>
      </div>
    </footer>

    <!-- Modal Proyek -->
    <transition name="modal-fade">
      <div
        v-if="selectedProject"
        class="fixed inset-0 z-[100] flex items-center justify-center p-6 bg-[#000000]/95 backdrop-blur-xl"
        @click.self="closeProject"
      >
        <div class="max-w-6xl w-full relative">
          <button
            @click="closeProject"
            class="absolute -top-20 right-0 text-6xl font-light text-white hover:rotate-90 transition-transform"
          >
            ×
          </button>
          <div
            class="grid lg:grid-cols-2 gap-20 items-center bg-[#f5f5f3] p-10 md:p-16 rounded-3xl shadow-2xl"
          >
            <div
              class="overflow-hidden rounded-xl shadow-2xl border-4 border-[#000000]/10"
            >
              <img
                :src="selectedProject.image"
                class="w-full aspect-video object-cover transform hover:scale-105 transition-transform duration-1000"
              />
            </div>
            <div>
              <p
                class="text-[11px] font-black text-[#000000]/40 uppercase tracking-[0.4em] mb-8"
              >
                {{ selectedProject.category }}
              </p>
              <h2
                class="text-5xl md:text-7xl font-black tracking-tighter mb-10 uppercase leading-none text-[#000000]"
              >
                {{ selectedProject.title }}
              </h2>
              <div class="w-24 h-3 bg-[#1e3a8a] mb-10"></div>
              <p
                class="text-xl text-[#000000]/80 mb-12 leading-relaxed font-medium"
              >
                {{ selectedProject.description }}
              </p>
              <button
                class="bg-[#000000] text-white px-12 py-5 text-[11px] font-black uppercase tracking-[0.3em] hover:scale-105 transition-all shadow-2xl rounded-full"
              >
                Lihat Case Study
              </button>
            </div>
          </div>
        </div>
      </div>
    </transition>
  </div>
</template>

<style scoped>
.nav-scrolled {
  height: 90px !important;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05);
}

/* Base Reveal Animation */
.reveal {
  opacity: 0;
  transform: translateY(60px);
  transition: all 1.2s cubic-bezier(0.16, 1, 0.3, 1);
}

.reveal.active {
  opacity: 1;
  transform: translateY(0);
}

/* Keyframe Animations */
@keyframes slide-up {
  from {
    opacity: 0;
    transform: translateY(40px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fade-in {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes expand-line {
  from {
    transform: scaleX(0);
  }
  to {
    transform: scaleX(1);
  }
}

@keyframes marquee {
  0% {
    transform: translateX(0);
  }
  100% {
    transform: translateX(-100%);
  }
}

/* Custom Animation Classes */
.animate-slide-up {
  animation: slide-up 1s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}
.animate-fade-in {
  animation: fade-in 1.5s ease-out forwards;
}
.animate-expand-line {
  animation: expand-line 1.2s cubic-bezier(0.16, 1, 0.3, 1) 0.5s forwards;
}
.animate-bounce-slow {
  animation: bounce-slow 3s infinite;
}

@keyframes bounce-slow {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(10px);
  }
}

/* Marquee Logic */
.marquee-container {
  display: flex;
}
.marquee-content {
  animation: marquee 25s linear infinite;
}

/* Transition Effects */
.modal-fade-enter-active,
.modal-fade-leave-active {
  transition: all 0.6s cubic-bezier(0.16, 1, 0.3, 1);
}
.modal-fade-enter-from,
.modal-fade-leave-to {
  opacity: 0;
  transform: scale(0.9);
}
</style>
