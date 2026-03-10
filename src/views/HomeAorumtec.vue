<template>
    <div>
        <HeaderAorumtec/>
        <HeroBanner/>

        <div class="container section">
            <FIlterBar
            :categoriaSelecionada="categoriaSelecionada"
            @trocar-categoria="trocarCategoria"
            />

            <ProductList :produtos="produtosFiltrados"/>
        </div>
        <FooterAorumtec/>
    </div>
</template>

<script>
import FIlterBar from '@/components/FIlterBar.vue';
import FooterAorumtec from '@/components/FooterAorumtec.vue';
import HeaderAorumtec from '@/components/HeaderAorumtec.vue';
import HeroBanner from '@/components/HeroBanner.vue';
import ProductList from '@/components/ProductList.vue';

import products from '../data/products'


export default {
    name: 'HomeAorumtec',
    components: {
        HeaderAorumtec,
        HeroBanner,
        FIlterBar,
        ProductList,
        FooterAorumtec
    },

    data() {
        return{
            categoriaSelecionada: 'Todos',
            produtos: products
        }
    },

    computed: {
        produtosFiltrados(){
            if(this.categoriaSelecionada === 'Todos'){
                return this.produtos
            }

            return this.produtos.filter(function(produto){
                return produto.categoria === this.categoriaSelecionada
            }.bind(this))
        }
    },

    methods: {
        trocarCategoria(novaCategoria){
            this.categoriaSelecionada = novaCategoria
        }
    }
}
</script>