<template>
  <div>
    <p>여기는 검색창이랑...자동완성 목록 + 마우스 오버하면 설명나오게..... 나오는..컴포넌트</p>
    <input class="searchBox" id="searchBox" type="text">
  </div>
</template>

<script>
export default {
    name: 'SearchBox',
    components: {
        
    }
}
</script>

<style>
    .searchBox{
        width: 40%;
        height: 30px;
        font-size: 25px;
    }
</style>