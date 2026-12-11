<script lang="ts" module>
  import { type LangRoute, isLangRoute } from "#lib/utils/lang.ts";

  interface NavigationItem extends Record<App.Lang, string> {
    route: LangRoute;
    footerOnly?: true;
  }

  export const navigationItems: NavigationItem[] = [
    {
      de: "Home",
      en: "Home",
      route: "/[lang=lang]",
      footerOnly: true
    },
    {
      de: "Firma",
      en: "Company",
      route: "/[lang=lang]/firma"
    },
    {
      de: "Team",
      en: "Team",
      route: "/[lang=lang]/team"
    },
    {
      de: "Angebot",
      en: "Portfolio",
      route: "/[lang=lang]/angebot"
    },
    {
      de: "Partner",
      en: "Partners",
      route: "/[lang=lang]/partner"
    },
    {
      de: "Kontakt",
      en: "Contact",
      route: "/[lang=lang]/kontakt"
    },
    {
      de: "Impressum",
      en: "Imprint",
      route: "/[lang=lang]/impressum",
      footerOnly: true
    },
    {
      de: "Datenschutz",
      en: "Privacy",
      route: "/[lang=lang]/datenschutz",
      footerOnly: true
    },
    {
      de: "Jobs",
      en: "Jobs",
      route: "/[lang=lang]/jobs"
    }
  ];
</script>

<script lang="ts">
  import { afterNavigate } from "$app/navigation";
  import { resolve } from "$app/paths";
  import { page } from "$app/state";
  import Menu from "@lucide/svelte/icons/menu";
  import X from "@lucide/svelte/icons/x";
  import Logo from "./logo.svelte";

  interface Props {
    lang: App.Lang;
  }

  const { lang }: Props = $props();

  let isHidden = $state(false);
  let isOpen = $state(false);
  let navigationRef: HTMLElement;
  let prevScrollY = 0;
  let scrollFrame = 0;

  const route = $derived(
    isLangRoute(page.route.id) ? page.route.id : "/[lang=lang]"
  );

  const toggleSrOnlyText = $derived({
    de: isOpen ? "Das Navigationsmenü zuklappen." : "Das Navigationsmenü aufklappen.",
    en: isOpen ? "Close the navigation menu." : "Open the navigation menu."
  }[lang]);

  const homeLinkSrOnlyText = $derived({
    de: "Zur Startseite gehen.",
    en: "Go to the homepage."
  }[lang]);

  const mainNavigationAriaLabel = $derived({
    de: "Hauptnavigation",
    en: "Main navigation"
  }[lang]);

  const mainNavigationItems = navigationItems.filter(item => !item.footerOnly);

  const toggle = () => {
    isOpen = !isOpen;
  };

  const handleOutsideClick = ({ target }: MouseEvent) => {
    if (isOpen && target instanceof Element && !navigationRef.contains(target)) {
      isOpen = false;
    }
  };

  const handleWindowScroll = () => {
    scrollFrame ||= requestAnimationFrame(() => {
      scrollFrame = 0;
      isHidden = window.scrollY > prevScrollY && window.scrollY > 100;

      if (isHidden && isOpen) {
        isOpen = false;
      }

      prevScrollY = window.scrollY;
    });
  };

  afterNavigate(() => {
    isOpen = false;
  });
</script>

<svelte:window onclick={handleOutsideClick} onscroll={handleWindowScroll} />

<nav
  bind:this={navigationRef}
  class={["navigation", { open: isOpen, hidden: isHidden }]}
  aria-label={mainNavigationAriaLabel}
>
  <div class="navigation-bar">
    <a
      class="navigation-bar-logo"
      href={resolve("/[lang=lang]", { lang })}
    >
      <span class="sr-only">{homeLinkSrOnlyText}</span>
      <div class="header-navigation-logo">
        <Logo name="swissplantBare" />
      </div>
    </a>
    <button
      id="navigation-bar-toggle"
      class="navigation-bar-toggle"
      aria-controls="navigation-expando"
      aria-expanded={isOpen}
      onclick={toggle}
      type="button"
    >
      <span class="sr-only">{toggleSrOnlyText}</span>
      <div class="navigation-bar-toggle-icon-menu"><Menu /></div>
      <div class="navigation-bar-toggle-icon-x"><X /></div>
    </button>
  </div>
  <div id="navigation-expando" class="navigation-expando">
    <ul class="navigation-list">
      {#each mainNavigationItems as item (item.route)}
        <li class="navigation-item">
          <a
            class="navigation-link"
            aria-current={item.route === route ? "page" : undefined}
            href={resolve(item.route, { lang })}
          >{item[lang]}</a>
        </li>
      {/each}
      <li class="navigation-item">
        <a
          class="navigation-language-toggle"
          aria-current={lang === "de" ? "true" : undefined}
          data-sveltekit-reset="false"
          href={resolve(route, { lang: "de" })}
        >DE</a>
        <a
          class="navigation-language-toggle"
          aria-current={lang === "en" ? "true" : undefined}
          data-sveltekit-reset="false"
          href={resolve(route, { lang: "en" })}
        >EN</a>
      </li>
    </ul>
  </div>
</nav>

<style lang="scss">
  @use "#lib/styles/media-queries" as media-queries;

  .navigation {
    position: fixed;
    inset: var(--space-16) 0 auto;
    z-index: 9;
    width: min(100% - var(--space-32), 480px);
    margin: auto;
    background-color: var(--color-white-90);
    border: 1px solid var(--color-black-05);
    border-radius: var(--space-16);
    box-shadow: 0 var(--space-4) var(--space-8) var(--color-black-05);
    backdrop-filter: blur(var(--space-8));

    @media (prefers-reduced-motion: no-preference) {
      transition:
        scale 0.3s ease-in-out,
        translate 0.3s ease-in-out;
    }

    &.hidden {
      scale: 0.9;
      translate: 0 calc(-100% - var(--space-16) - var(--space-8));
    }

    a {
      text-decoration: none;
    }
  }

  .navigation-bar,
  .navigation-list {
    padding: 0;
    margin: 0;
    list-style-type: "";
  }

  .navigation-bar {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    padding: var(--space-24);

    @include media-queries.above-phone {
      padding: var(--space-32);
    }
  }

  .navigation-bar-logo,
  .navigation-bar-toggle {
    display: grid;
    place-content: center;
  }

  .navigation-bar-toggle {
    display: grid;
    grid-template-areas: "all";
    place-items: center;
    width: var(--space-32);
    height: var(--space-32);
    background: 0;
    border: 0;
  }

  .navigation-expando {
    display: grid;
    grid-template-rows: 0fr;
    contain: content;

    @media (prefers-reduced-motion: no-preference) {
      transition: grid-template-rows 0.3s ease-in-out;
    }

    .open & {
      grid-template-rows: 1fr;
    }
  }

  .navigation-bar-toggle-icon-menu,
  .navigation-bar-toggle-icon-x {
    grid-area: all;
    width: var(--space-24);
    height: var(--space-24);

    @media (prefers-reduced-motion: no-preference) {
      transition:
        scale 0.3s ease-in-out,
        opacity 0.3s ease-in-out;
    }
  }

  .open .navigation-bar-toggle-icon-menu {
    opacity: 0;
    scale: 0;
  }

  .navigation-bar-toggle-icon-x {
    opacity: 0;
    scale: 0;

    .open & {
      opacity: 1;
      scale: 1;
    }
  }

  .navigation-list {
    display: grid;
    visibility: hidden;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    overflow: hidden;

    @media (prefers-reduced-motion: no-preference) {
      transition: visibility 0.3s;
    }

    .open & {
      visibility: unset;
    }
  }

  .navigation-item {
    &:nth-child(-n + 2) {
      border-top: 1px solid var(--color-black-05);
    }

    &:not(:last-child) {
      border-bottom: 1px solid var(--color-black-05);
    }

    &:nth-child(odd) {
      border-right: 0.5px solid var(--color-black-05);
    }

    &:nth-child(even) {
      border-left: 0.5px solid var(--color-black-05);
    }

    &:last-child {
      grid-column: span 2;
      text-align: center;
      border: 0;
    }
  }

  .navigation-link {
    display: block;
    padding: var(--space-16);
    text-align: center;
  }

  .navigation-language-toggle {
    display: inline-block;
    padding: var(--space-16);
    background: 0;
    border: 0;
  }

  .navigation-link,
  .navigation-language-toggle {
    &[aria-current] {
      // safari workaround
      text-decoration-line: underline;
      text-decoration-thickness: 2px;
      text-decoration-color: var(--color-brand);
    }
  }

  .header-navigation-logo {
    width: 121px;
    height: var(--space-32);
    color: var(--color-brand);
  }
</style>
