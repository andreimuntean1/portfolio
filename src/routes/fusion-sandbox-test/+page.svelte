<script lang="ts">
  import { onMount } from "svelte";

  // Load the embed script on mount so it runs on both a full page load and
  // client-side navigation (a <script> in <svelte:head> only runs on the
  // former).
  onMount(() => {
    const script = document.createElement("script");
    script.src = "https://api.sandbox-fusion.vesaliuslabs.com/embed/forms.v1.cd868122c4.js";
    script.integrity =
      "sha384-/2Unf9eRJ8al/NaxMm7Iy+yTO/Njq2iMxIWnGC8yGmnYQboMqL7RMPSOgBg8n3Y0";
    script.crossOrigin = "anonymous";
    script.async = true;
    document.body.appendChild(script);

    return () => script.remove();
  });
</script>

<svelte:head>
  <title>Fusion sandbox test</title>
  <meta name="robots" content="noindex, nofollow" />
</svelte:head>

<div class="form" data-fusion-form="frm_mvw7bzzbmrcm"></div>

<style>
  .form {
    width: 100%;
    max-width: 640px;
  }
</style>
