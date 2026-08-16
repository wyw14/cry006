<script setup lang="ts">const modules = ["Token 掩码", "CSV 流式校验", "幂等确认", "原子入库和审计统计"]</script>
<template><main><h1>Token 资产与批量导入管理平台</h1><ul><li v-for="item in modules" :key="item">{{ item }}</li></ul></main></template>
<style>body{font-family:system-ui;background:#f5f7fb}main{max-width:900px;margin:3rem auto;background:white;padding:2rem;border-radius:16px}</style>
