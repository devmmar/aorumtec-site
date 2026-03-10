<template>
    <section class="hero">
        <div class="container hero-content">
            <h2>Os melhores notebooks e aparelhos para você</h2>
            <p>
                Conheça o catálogo da AorumTec com notebooks, celulares e desktops selecionados.
            </p>

            <el-button type="warning" size="medium" class="buttons">
                Ver catálogo
            </el-button>
        </div>
    </section>
</template>

<script>
    export default{
        name: 'HeroBanner'
    }
</script>

<style scoped>
    .hero{
        background: linear-gradient(135deg, #111, #2b2b2b);
        color: white;
        padding: 80px 0;
        text-align: center;
    }

    .hero-content h2{
        font-size: 38px;
        margin-bottom: 20px;
    }

    .hero-content p{
        max-width: 700px;
        margin: 0 auto 25px auto;
        font-size: 18px;
        line-height: 1.6;
    }
</style>