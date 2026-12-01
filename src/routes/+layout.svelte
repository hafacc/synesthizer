<script lang="ts">
  import { ModeWatcher } from "mode-watcher";
  import type { Snippet } from "svelte";
  import "@fontsource-variable/hanken-grotesk";
  import "../app.css";
  import UpdatePrompt from "../lib/components/UpdatePrompt.svelte";

  const { children }: { children: Snippet } = $props();

  const name = "Synesthizer";
  const description =
    "A synesthetic synthesizer that turns images into piano compositions.";
  const siteUrl = "https://synesthizer.hafa.cc/";
  const imageUrl = `${siteUrl}og.png`;
  const jsonLd = {
    "@context": "https://schema.org",
    "@type": "WebApplication",
    name,
    url: siteUrl,
    description,
    applicationCategory: "MultimediaApplication",
    operatingSystem: "Any",
    browserRequirements: "Requires JavaScript",
    isAccessibleForFree: true,
    offers: { "@type": "Offer", price: "0", priceCurrency: "USD" },
    sameAs: ["https://github.com/hafacc/synesthizer"],
  };
  // the closing tag is split so it cannot end this block
  const jsonLdTag = `<script type="application/ld+json">${JSON.stringify(jsonLd)}</${"script"}>`;
</script>

<svelte:head>
  <title>{name}</title>
  <meta name="description" content={description} />
  <meta name="application-name" content={name} />
  <link rel="canonical" href={siteUrl} />
  <meta property="og:type" content="website" />
  <meta property="og:url" content={siteUrl} />
  <meta property="og:site_name" content={name} />
  <meta property="og:title" content={name} />
  <meta property="og:description" content={description} />
  <meta property="og:locale" content="en_US" />
  <meta property="og:image" content={imageUrl} />
  <meta property="og:image:width" content="1200" />
  <meta property="og:image:height" content="630" />
  <meta property="og:image:alt" content={name} />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content={name} />
  <meta name="twitter:description" content={description} />
  <meta name="twitter:image" content={imageUrl} />
  {@html jsonLdTag}
</svelte:head>

<!-- "theme" is the key next-themes stored the choice under -->
<ModeWatcher
  modeStorageKey="theme"
  themeColors={{ light: "#f4f4f2", dark: "#17181b" }}
/>
{@render children()}
<UpdatePrompt />
