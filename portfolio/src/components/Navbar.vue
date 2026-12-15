<template>
  <nav class="navbar" aria-label="Main navigation">
    <a href="#home" class="logo" @click="closeMenu">
      <span class="logo-full">Eduardo Freitas Fernandes</span>
      <span class="logo-short">Eduardo Fernandes</span>
    </a>

    <div class="navbar-end">
      <button
        class="theme-toggle mobile-theme-toggle"
        @click="toggleTheme"
        :aria-label="isDark ? 'Switch to light mode' : 'Switch to dark mode'"
      >
        <svg
          v-if="isDark"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          aria-hidden="true"
        >
          <circle cx="12" cy="12" r="4" />
          <path
            stroke-linecap="round"
            d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M4.93 19.07l1.41-1.41M17.66 6.34l1.41-1.41"
          />
        </svg>
        <svg
          v-else
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          aria-hidden="true"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"
          />
        </svg>
      </button>

      <button
        class="menu-toggle"
        @click="isOpen = !isOpen"
        :aria-expanded="isOpen"
        aria-controls="nav-drawer"
        aria-label="Toggle navigation menu"
      >
        <svg
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          aria-hidden="true"
        >
          <path
            v-if="!isOpen"
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M4 6h16M4 12h16M4 18h16"
          />
          <path
            v-else
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M6 18L18 6M6 6l12 12"
          />
        </svg>
      </button>
    </div>

    <div
      class="drawer-backdrop"
      :class="{ 'is-open': isOpen }"
      aria-hidden="true"
      @click="closeMenu"
    ></div>

    <ul id="nav-drawer" class="nav-links" :class="{ 'is-open': isOpen }">
      <li class="drawer-header">
        <span class="drawer-title">Menu</span>
        <button
          class="drawer-close"
          @click="closeMenu"
          aria-label="Close navigation menu"
        >
          <svg
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            aria-hidden="true"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M6 18L18 6M6 6l12 12"
            />
          </svg>
        </button>
      </li>
      <li>
        <a
          href="#about"
          @click="isOpen = false"
          :class="{ 'is-active': activeSection === 'about' }"
          >About</a
        >
      </li>
      <li>
        <a
          href="#experience"
          @click="isOpen = false"
          :class="{ 'is-active': activeSection === 'experience' }"
          >Experience</a
        >
      </li>
      <li>
        <a
          href="#projects"
          @click="isOpen = false"
          :class="{ 'is-active': activeSection === 'projects' }"
          >Projects</a
        >
      </li>
      <li>
        <a
          href="#skills"
          @click="isOpen = false"
          :class="{ 'is-active': activeSection === 'skills' }"
          >Skills</a
        >
      </li>
      <li>
        <a
          href="#certifications"
          @click="isOpen = false"
          :class="{ 'is-active': activeSection === 'certifications' }"
          >Certifications</a
        >
      </li>
      <li>
        <a
          href="#education"
          @click="isOpen = false"
          :class="{ 'is-active': activeSection === 'education' }"
          >Education</a
        >
      </li>
      <li>
        <a
          href="#contact"
          @click="isOpen = false"
          :class="{ 'is-active': activeSection === 'contact' }"
          >Contacts</a
        >
      </li>
      <li class="nav-cv-item">
        <a
          href="/cv.pdf"
          class="cv-btn"
          target="_blank"
          rel="noopener noreferrer"
          @click="closeMenu"
          >CV</a
        >
      </li>
    </ul>
  </nav>
</template>

<script setup>
import { ref, watch, onMounted, onUnmounted } from "vue";
import { useScrollSpy } from "../composables/useScrollSpy.js";
import { useTheme } from "../composables/useTheme.js";

const isOpen = ref(false);
const { isDark, toggleTheme } = useTheme();
const { activeSection } = useScrollSpy([
  "about",
  "experience",
  "projects",
  "skills",
  "certifications",
  "education",
  "contact",
]);

const closeMenu = () => {
  isOpen.value = false;
};

const handleKeydown = (event) => {
  if (event.key === "Escape" && isOpen.value) {
    closeMenu();
  }
};

watch(isOpen, (open) => {
  document.body.style.overflow = open ? "hidden" : "";
});

onMounted(() => {
  window.addEventListener("keydown", handleKeydown);
});

onUnmounted(() => {
  window.removeEventListener("keydown", handleKeydown);
  document.body.style.overflow = "";
});
</script>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  width: 100%;
  background: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
  padding: 1.2rem 1.5rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  z-index: 100;
  box-sizing: border-box;
}

.logo {
  font-weight: 700;
  font-size: 1.15rem;
  white-space: nowrap;
  color: var(--color-text);
  text-decoration: none;
}

.logo-short {
  display: none;
}

/* Right-side group: theme toggle + hamburger */
.navbar-end {
  display: none;
  align-items: center;
  gap: 0.25rem;
}

.mobile-theme-toggle {
  display: none;
}

.drawer-backdrop {
  display: none;
}

.drawer-header {
  display: none;
}

.theme-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  background: none;
  border: none;
  cursor: pointer;
  color: var(--color-text-nav);
  border-radius: var(--radius-sm);
  transition:
    color 0.2s ease,
    background-color 0.2s ease;
  padding: 0;
}

.theme-toggle svg {
  width: 18px;
  height: 18px;
}

.theme-toggle:hover {
  color: var(--color-accent);
  background-color: var(--color-surface-alt);
}

.nav-links {
  display: flex;
  align-items: center;
  list-style: none;
  gap: 1.2rem;
  margin: 0;
  padding: 0;
}

.nav-links a {
  text-decoration: none;
  color: var(--color-text-nav);
  font-weight: 500;
  padding: 0.35rem 0.5rem;
  border-radius: var(--radius-sm);
  transition:
    color 0.2s ease,
    background-color 0.2s ease;
}

.nav-links a:hover {
  background-color: var(--color-surface-alt);
  color: var(--color-text);
}

/* Active link (scrollspy) */
.nav-links a.is-active {
  color: var(--color-accent);
  background-color: color-mix(in srgb, var(--color-accent) 8%, transparent);
  font-weight: 600;
}

/* CV Button */
.cv-btn {
  padding: 0.45rem 0.9rem;
  border: 1px solid var(--color-accent);
  border-radius: var(--radius-pill);
  color: var(--color-accent);
  font-weight: 600;
  transition: all 0.25s ease;
  background: transparent;
}

.cv-btn:hover {
  background: var(--color-accent);
  color: var(--color-surface);
  transform: translateY(-1px);
}

/* cv-btn should never show the active indicator */
.cv-btn.is-active {
  background: var(--color-accent);
  color: var(--color-surface);
}

/* Menu Toggle Button */
.menu-toggle {
  display: none;
  background: none;
  border: none;
  cursor: pointer;
  color: var(--color-text-nav);
  padding: 0.5rem;
}

.menu-toggle svg {
  width: 24px;
  height: 24px;
}

/* Responsive Rules */
@media (max-width: 1024px) {
  .navbar {
    padding: 0.65rem 1rem;
    min-height: 56px;
    background: color-mix(in srgb, var(--color-surface) 88%, transparent);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
  }

  .logo-full {
    display: none;
  }

  .logo-short {
    display: inline;
    font-size: 1.05rem;
  }

  .navbar-end {
    display: flex;
  }

  .menu-toggle {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 44px;
    height: 44px;
    padding: 0;
    border-radius: var(--radius-sm);
  }

  .drawer-backdrop {
    display: block;
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.45);
    backdrop-filter: blur(2px);
    -webkit-backdrop-filter: blur(2px);
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.25s ease;
    z-index: 150;
  }

  .drawer-backdrop.is-open {
    opacity: 1;
    pointer-events: auto;
  }

  .nav-links {
    position: fixed;
    top: 0;
    right: 0;
    height: 100dvh;
    width: min(80vw, 300px);
    flex-direction: column;
    align-items: stretch;
    gap: 0.25rem;
    background: var(--color-surface);
    border-left: 1px solid var(--color-border);
    padding: 1rem 1rem calc(1.25rem + env(safe-area-inset-bottom));
    box-shadow: var(--shadow-lg);
    transform: translateX(100%);
    transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
    z-index: 200;
    box-sizing: border-box;
    overflow-y: auto;
  }

  .nav-links.is-open {
    transform: translateX(0);
  }

  .drawer-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0.25rem 0.25rem 0.75rem;
    margin-bottom: 0.5rem;
    border-bottom: 1px solid var(--color-border);
  }

  .drawer-title {
    font-size: 0.85rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    color: var(--color-text-muted);
  }

  .drawer-close {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 40px;
    height: 40px;
    background: none;
    border: none;
    color: var(--color-text-nav);
    cursor: pointer;
    border-radius: var(--radius-sm);
  }

  .drawer-close svg {
    width: 22px;
    height: 22px;
  }

  .nav-links li {
    width: 100%;
  }

  .nav-links a {
    display: flex;
    align-items: center;
    min-height: 48px;
    padding: 0 0.85rem;
    font-size: 1rem;
    border-radius: var(--radius-md);
  }

  .nav-cv-item {
    margin-top: auto;
    padding-top: 1rem;
  }

  .nav-links a.cv-btn {
    justify-content: center;
    background: var(--color-accent);
    color: var(--color-surface);
    border-color: var(--color-accent);
  }
}

@media (max-width: 768px) {
  .mobile-theme-toggle {
    display: flex;
    width: 44px;
    height: 44px;
  }
}
</style>
