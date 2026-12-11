<script lang="ts">
  import { resolve } from "$app/paths";
  import ContactLink from "./contact-link.svelte";
  import Logo from "./logo.svelte";
  import { navigationItems } from "./navigation.svelte";

  interface Props {
    lang: App.Lang;
  }

  const { lang }: Props = $props();
  const year = new Date().getFullYear();

  const text = $derived({
    de: {
      address: "Adresse",
      contact: "Kontakt",
      openingHours: "Öffnungszeiten",
      openingHoursValue: "Montag bis Freitag\n07:30–11:45 Uhr\n13:30–17:30 Uhr",
      navigationAriaLabel: "Navigation in der Fusszeile"
    },
    en: {
      address: "Address",
      contact: "Contact",
      openingHours: "Opening hours",
      openingHoursValue: "Mondays to Fridays\n07:30–11:45\n13:30–17:30",
      navigationAriaLabel: "Footer navigation"
    }
  }[lang]);
</script>

<footer class="footer">
  <div class="footer-content">
    <div aria-hidden="true">
      <div class="footer-logo">
        <Logo name="swissplantBare" />
      </div>
      <div class="footer-logo">
        <Logo name="agriplantBare" />
      </div>
    </div>
    <div>
      <h2 class="footer-label">{text.address}</h2>
      <p>
        Spitzallmendweg 11c<br />
        CH-3225 Müntschemier
      </p>
    </div>
    <div>
      <h2 class="footer-label">{text.contact}</h2>
      <p>
        <ContactLink kind="phone" value="KzQxIDMyIDMxMyA1MiAxMA==" />
        <br />
        <ContactLink kind="email" value="aW5mb0Bzd2lzc3BsYW50LmNo" />
        <br />
        <ContactLink kind="email" value="aW5mb0BhZ3JpcGxhbnQuY2g=" />
      </p>
    </div>
    <div>
      <h2 class="footer-label">{text.openingHours}</h2>
      <p class="footer-opening-hours">
        {text.openingHoursValue}
      </p>
    </div>
  </div>
  <hr class="footer-hr" />
  <nav class="footer-navigation" aria-label={text.navigationAriaLabel}>
    <ul class="footer-navigation-list">
      {#each navigationItems as item (item.route)}
        <li>
          <a href={resolve(item.route, { lang })}>
            {item[lang]}
          </a>
        </li>
      {/each}
    </ul>
  </nav>
  <p class="footer-copyright">
    &copy; SwissPlant GmbH & AgriPlant AG {year}
  </p>
</footer>

<style lang="scss">
  @use "#lib/styles/media-queries" as media-queries;

  .footer {
    padding: var(--space-64) var(--space-32);
    font-size: var(--type-16);
    color: var(--color-white);
    background-color: var(--color-text);
    border-top: 5px solid var(--color-brand);

    @include media-queries.above-phone {
      padding: var(--space-64);
    }

    > * {
      width: min(900px, 100%);
      margin: auto;
    }
  }

  .footer-hr {
    margin: var(--space-48) auto;
    background-color: var(--color-white-05);
  }

  .footer-content {
    display: grid;
    gap: var(--space-32);

    @include media-queries.above-phone {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    @include media-queries.above-tablet {
      grid-template-columns: repeat(4, minmax(0, 1fr));
    }
  }

  .footer-label {
    margin-bottom: var(--space-4);
    font-size: var(--type-12);
    line-height: var(--line-height);
    color: var(--color-white-65);
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  .footer-opening-hours {
    font-variant-numeric: tabular-nums;
    white-space: pre-line;
  }

  .footer-copyright {
    @include media-queries.above-phone {
      text-align: center;
      text-wrap: balance;
    }
  }

  .footer-navigation {
    margin-bottom: var(--space-32);
  }

  .footer-navigation-list {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: var(--space-8) var(--space-24);
    padding: 0;
    list-style-type: "";

    @include media-queries.above-phone {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
    }
  }

  .footer-logo {
    width: 100px;
    height: 30px;
    color: var(--color-brand);

    & + & {
      margin-top: var(--space-4);
    }
  }
</style>
