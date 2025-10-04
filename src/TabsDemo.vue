<script setup>
import Tab from "@/components/Tabs/Tab.vue";
import TabPanel from "@/components/Tabs/TabPanel.vue";
import Tabs from "@/components/Tabs/Tabs.vue";
import { library } from "@fortawesome/fontawesome-svg-core";
import { far } from "@fortawesome/free-regular-svg-icons";
import { fas } from "@fortawesome/free-solid-svg-icons";
import { FontAwesomeIcon } from "@fortawesome/vue-fontawesome";

library.add(fas, far);
</script>

<template>
  <div class="flex gap-4">
    <Tabs defaultTab="tab1">
      <template #tabs>
        <Tab id="tab1">Tab 1</Tab>
        <Tab id="tab2">Tab 2</Tab>
        <Tab id="tab3">Tab 3</Tab>
      </template>

      <template #panels>
        <TabPanel id="tab1">Content for Tab 1</TabPanel>
        <TabPanel id="tab2">Content for Tab 2</TabPanel>
        <TabPanel id="tab3">Content for Tab 3</TabPanel>
      </template>
    </Tabs>

    <Tabs defaultTab="tab1" variant="pills">
      <template #tabs>
        <Tab id="tab1">
          <FontAwesomeIcon icon="fa-solid fa-user" class="w-4 h-4" />
        </Tab>
        <Tab id="tab2">
          <FontAwesomeIcon icon="fa-solid fa-home" class="w-4 h-4" />
        </Tab>
        <Tab id="tab3">
          <FontAwesomeIcon icon="fa-solid fa-search" class="w-4 h-4" />
        </Tab>
      </template>

      <template #panels>
        <TabPanel id="tab1">Content for Tab 1</TabPanel>
        <TabPanel id="tab2">Content for Tab 2</TabPanel>
        <TabPanel id="tab3">Content for Tab 3</TabPanel>
      </template>
    </Tabs>

    <Tabs defaultTab="tab1" variant="underline">
      <template #tabs>
        <Tab id="tab1">
            <img src="https://vuejs.org/images/logo.png" alt="Vue Logo" class="w-10 h-10"/>
        </Tab>
        <Tab id="tab2">
            <img src="https://media.tenor.com/_WZy7E7hoTcAAAAM/cat-smile.gif" alt="Cat" class="w-10 h-auto"/>
        </Tab>
        <Tab id="tab3">
            <video class="w-10 h-auto align-middle" autoplay muted loop>
                <source src="https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.webm" type="video/webm">
                Your browser does not support the video tag.
            </video>
        </Tab>
      </template>

      <template #panels>
        <TabPanel id="tab1">Content for Tab 1</TabPanel>
        <TabPanel id="tab2">Content for Tab 2</TabPanel>
        <TabPanel id="tab3">Content for Tab 3</TabPanel>
      </template>
    </Tabs>
  </div>
</template>
