<script setup lang="ts">

</script>

<template>
  <UDashboardPanel id="approvals">
    <template #header>
      <UDashboardNavbar title="Approvals" :ui="{ right: 'gap-3' }">
        <template #leading>
          <UDashboardSidebarCollapse />
        </template>

        <template #right>
          <UTooltip text="Notifications" :shortcuts="['N']">
            <UButton
              color="neutral"
              variant="ghost"
              square
            >
              <UChip color="error" inset>
                <UIcon name="i-lucide-bell" class="size-5 shrink-0" />
              </UChip>
            </UButton>
          </UTooltip>
        </template>
      </UDashboardNavbar>
    </template>

    <template #body>
      <h2>Hello World</h2>
    </template>
  </UDashboardPanel>
</template>
