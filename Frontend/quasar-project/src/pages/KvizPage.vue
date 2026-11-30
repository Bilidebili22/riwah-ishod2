<template>
  <q-page class="flex flex-center">
    <q-page><h5>THE BIG INTERNET CONNECTION LOSS, OUR NOUR</h5></q-page>
    <div class="q-pa-md q-gutter-sm">
  <q-banner :class="$q.dark.isActive ? 'bg-grey-9' : 'bg-grey-3'">
    <template #avatar>
      <q-icon name="signal_wifi_off" color="primary" />
    </template>
    You have totaly lost connection to the internet. This app is offline dumbass.
    <template #action>
      <q-btn flat color="primary" label="Turn on Wifi" />
    </template>
  </q-banner>

</div>
  </q-page>
</template>

<script setup>
//
</script>