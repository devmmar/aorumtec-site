<template>
    <header class="header">
        <div class="container header-content">
            <h1 class="logo">AorumTec</h1>

            <nav class="menu">
                <a href="#">Início</a>
                <a href="#">Catálogo</a>
                <a href="#">Contato</a>
            </nav>
        </div>
    </header>
</template>

<script>
    export default{
        name: 'HeaderAorumtec'
    }
</script>

<style scoped>

    .header{
        background: #000;
        color: #ffc700;
        padding: 10px 0;
    }

    .header-content{
        display: flex;
        justify-content: space-between;
        align-items: center;
    }

    .logo{
        font-size: 28px;
        font-weight: bold;
    }

    .menu{
        display: flex;
        gap: 20px
    }

    .menu a{
        color: #ffc700;
        font-weight: bold;
    }

</style>