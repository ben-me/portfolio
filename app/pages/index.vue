<script setup lang="ts">
const { t } = useI18n();
definePageMeta({
  layout: "home",
  layoutTransition: { name: "home" },
});
useSeoMeta({
  title: "Homepage",
  description: t("home_meta_description"),
});
</script>

<template>
  <section>
    <div class="hero">
      <h1>
        <div>
          <span>Benedikt</span>
        </div>
        <br>
        <div>
          <span>Mehler</span>
        </div>
      </h1>
      <h2>
        <span aria-hidden="true">{{ $t('home_tagline') }}</span>
        <span>{{ $t('home_tagline') }}</span>
      </h2>
    </div>
    <p class="press-start">
      {{ $t('home_press_start') }}
    </p>
    <NavMenu />
  </section>
</template>

<style scoped>
section {
  --first-animation: 1.2s;
  --second-animation: calc(var(--first-animation) + 0.6s);
  --third-animation: calc(var(--second-animation) + 0.6s);
  --fourth-animation: calc(var(--third-animation) + 0.6s);
  display: grid;
  gap: 1rem;
  justify-items: center;
  overflow: hidden;
  width: 100%;

  @media --xl {
    max-width: 75rem;
  }

  @media (prefers-reduced-motion: no-preference) {
    nav {
      animation: fade 0.5s cubic-bezier(0.16, 1, 0.3, 1) var(--third-animation) both;
    }
  }
}

.hero {
  display: grid;
  gap: 2rem;
  text-align: center;
  place-items: center;

  h1 {
    text-transform: uppercase;
    font-family: "Jersey 10";
    line-height: 0.78;
    transform: skewX(-18deg);
    filter: var(--outline);

    span {
      display: inline-block;
      line-height: 0.6;
      background: linear-gradient(
        var(--c-green-500) 9%,
        var(--c-green-300) 10%,
        var(--c-green-300) 24%,
        var(--c-green-100) 25%,
        var(--c-green-100) 40%,
        var(--c-white) 40%,
        var(--c-white) 60%,
        var(--c-green-100) 60%,
        var(--c-green-100) 75%,
        var(--c-green-300) 75%,
        var(--c-green-300) 90%,
        var(--c-green-500) 90%
      );
      background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    div {
      display: inline-block;
      @media (prefers-reduced-motion: no-preference) {
        animation-duration: 0.5s;
        animation-timing-function: ease-in;
        animation-fill-mode: both;

        &:first-of-type {
          animation-name: slide-in-left;
          animation-delay: 0.4s;
        }

        &:last-of-type {
          animation-name: slide-in-right;
          animation-delay: 0.8s;
        }
      }
    }
  }

  h2 {
    font-family: "Jersey 10";
    font-size: var(--fs-3);
    letter-spacing: 3px;
    max-width: 30ch;
    display: grid;
    justify-items: center;
    filter: var(--outline);
    color: var(--c-cream-300);

    span {
      max-width: 80%;
      grid-area: 1 / 1;

      @media (prefers-reduced-motion: no-preference) {
        animation-duration: 0.8s;
        animation-timing-function: ease-in;
        animation-fill-mode: both;
        animation-delay: var(--first-animation);

        &:first-child {
          animation-name: slide-in-left;
        }

        &:last-child {
          animation-name: slide-in-right;
        }
      }
    }
  }
}

p {
  font-family: "Jersey 15";
  font-size: var(--fs-0);
  color: hsl(from var(--c-black) h s l / 0.6);

  @media (prefers-reduced-motion: no-preference) {
    opacity: 0;
    animation: press-start-blink 2s linear var(--fourth-animation) infinite;
  }
}

@keyframes slide-in-left {
  from {
    opacity: 0;
    transform: translateX(-120vw);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes slide-in-right {
  from {
    opacity: 0;
    transform: translateX(120vw);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes fade {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes press-start-blink {
  0%,
  49.9% {
    opacity: 1;
  }
  50%,
  100% {
    opacity: 0;
  }
}
</style>
