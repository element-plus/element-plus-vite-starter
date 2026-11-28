<script setup lang="ts">
const rows = [
  { task: 'Write docs', status: 'Draft' },
  { task: 'Test theme', status: 'Done' },
]
</script>

<template>
  <section class="theming-demo mx-auto max-w-2xl px-4 text-left">
    <h1>Table Theming</h1>

    <h2>Shared Sass theme</h2>
    <el-table :data="rows">
      <el-table-column prop="task" label="Task" />
      <el-table-column prop="status" label="Status" />
    </el-table>

    <h2>Per-table CSS override</h2>
    <el-table class="accent-table" :data="rows">
      <el-table-column prop="task" label="Task" />
      <el-table-column prop="status" label="Status" />
    </el-table>
  </section>
</template>

<style scoped>
.theming-demo {
  /* Let the route content shrink when the tables are wider than the available space. */
  contain: inline-size;
}

.accent-table {
  --ep-table-header-bg-color: var(--ep-color-primary-light-8);
}
</style>
