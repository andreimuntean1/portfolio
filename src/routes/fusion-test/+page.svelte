<script lang="ts">
  import { onMount } from "svelte";

  // Load the embed script on mount so it runs on both a full page load and
  // client-side navigation (a <script> in <svelte:head> only runs on the
  // former).
  onMount(() => {
    const script = document.createElement("script");
    script.src = "https://hub-api.peptual.com/embed/forms.v1.c155a16160.js";
    script.integrity =
      "sha384-kn0DtddIvqUdA84Js3WjaxbduakVlz2gPAgAcWgmOofiw6yxaNGIvt2B2UnPgROg";
    script.crossOrigin = "anonymous";
    script.async = true;
    document.body.appendChild(script);

    return () => script.remove();
  });
</script>

<svelte:head>
  <title>Fusion test</title>
  <meta name="robots" content="noindex, nofollow" />
</svelte:head>

<div class="form" data-fusion-form="frm_ua37gxr91nwp"></div>

<style>
  .form {
    width: 100%;
    max-width: 640px;
  }
</style>
