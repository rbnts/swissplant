<script lang="ts">
  import type { Snippet } from "svelte";

  interface Props {
    children: Snippet;
  }

  const { children }: Props = $props();
</script>

<section class="content">
  {@render children()}
</section>

<style lang="scss">
  .content {
    width: min(calc(100% - var(--space-64)), 64ch);
    margin: var(--space-64) auto;

    :global {
      > * + * {
        margin-top: 1em;
      }

      table {
        width: 100%;
        overflow: clip;
        border-spacing: 0;
        border: 1px solid var(--color-black-05);
        border-radius: var(--space-16);

        tr:nth-child(odd) {
          background-color: var(--color-black-05);
        }

        td {
          padding: var(--space-8);
          hyphens: auto;
          /* stylelint-disable-next-line plugin/use-baseline -- progressive enhancement */
          hyphenate-limit-chars: auto 8 4;

          &:first-child {
            font-weight: 700;
          }
        }
      }

      a {
        color: var(--color-brand);
      }

      iframe {
        width: calc(100% + var(--space-32));
        margin-inline: calc(var(--space-16) * -1);
      }
    }
  }
</style>
