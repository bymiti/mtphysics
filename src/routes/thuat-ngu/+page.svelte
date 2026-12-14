<!-- Synced from bymiti/mtmath by scripts/sync-core.sh. Do not edit it here; change it in mtmath and sync again. -->
<script>
  import GlossaryPage from '#lib/core/glossary-page.svelte';

  let { data } = $props();
</script>

<GlossaryPage sections={data.sections} />
