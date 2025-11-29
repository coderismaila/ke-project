<script setup lang="ts">
import type { NavigationMenuItem } from "@nuxt/ui";

const open = ref(false);

const links = [[{
  label: "Dashboard",
  icon: "i-lucide-home",
  to: "/dashboard",
  onSelect: () => {
    open.value = false;
  },
}, {
  label: "Projects",
  icon: "i-lucide-utility-pole",
  to: "/projects",
  badge: "4",
  onSelect: () => {
    open.value = false;
  },
}, {
  label: "Approvals",
  icon: "i-lucide-check",
  to: "/approvals",
  onSelect: () => {
    open.value = false;
  },
}, {
  label: "Settings",
  to: "/settings",
  icon: "i-lucide-wrench",
  defaultOpen: true,
  type: "trigger",
  children: [{
    label: "General",
    to: "/settings",
    exact: true,
    onSelect: () => {
      open.value = false;
    },
  }, {
    label: "Members",
    to: "/settings/members",
    onSelect: () => {
      open.value = false;
    },
  }, {
    label: "Notifications",
    to: "/settings/notifications",
    onSelect: () => {
      open.value = false;
    },
  }, {
    label: "Security",
    to: "/settings/security",
    onSelect: () => {
      open.value = false;
    },
  }],
}], [{
  label: "Help & Support",
  icon: "i-lucide-info",
  to: "https://github.com/ismailah28",
  target: "_blank",
}]] satisfies NavigationMenuItem[][];

const groups = computed(() => [{
  id: "links",
  label: "Go to",
  items: links.flat(),
}]);
</script>

<template>
  <UDashboardGroup unit="rem">
    <UDashboardSidebar
      id="default"
      v-model:open="open"
      collapsible
      resizable
      class="bg-elevated/25"
      :ui="{ footer: 'lg:border-t lg:border-default' }"
    >
      <template #header="{ collapsed }">
        <UButton
          label="KE 3rd Party Projects"
          :avatar="{
            src: '/images/ke-logo.sv',
            text: 'P',
            size: 'md',
            style: { ui: { root: 'rounded-none squircle' } },
            alt: 'Projects',
          }"
          color="neutral"
          variant="ghost"
          block
          :square="collapsed"
          class="data-[state=open]:bg-elevated"
          :class="[!collapsed && 'py-2']"
          :ui="{
            base: 'justify-start',
          }"
        />
      </template>

      <template #default="{ collapsed }">
        <UDashboardSearchButton :collapsed="collapsed" class="bg-transparent ring-default" />

        <UNavigationMenu
          :collapsed="collapsed"
          :items="links[0]"
          orientation="vertical"
          tooltip
          popover
        />

        <UNavigationMenu
          :collapsed="collapsed"
          :items="links[1]"
          orientation="vertical"
          tooltip
          class="mt-auto"
        />
      </template>

      <template #footer="{ collapsed }">
        <UserMenu :collapsed="collapsed" />
      </template>
    </UDashboardSidebar>

    <UDashboardSearch :groups="groups" />

    <slot />

    <NotificationsSlideover />
  </UDashboardGroup>
</template>

<style>
.squircle {
  mask-image: url("/images/ke-logo-white.svg");
  mask-size: contain;
  mask-position: center;
  mask-repeat: no-repeat;
}
</style>
