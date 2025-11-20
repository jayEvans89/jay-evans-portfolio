<script>
	import PanelSection from '$lib/components/panel-section/panel-section.svelte';
	import Sidebar from '$lib/components/sidebar/sidebar.svelte';

</script>

<section class="about-page">
  <Sidebar>
    <PanelSection title="personal-info" active>
      <p>Hello</p>
    </PanelSection>
  </Sidebar>
</section>

<style lang="scss">
  .about-page {
    display: flex;
    height: 100%;
  }
</style>
