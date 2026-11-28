<template>
    <div class="mx-auto" style="max-width: 700px;">
        <div class="card">
            <img :src="burguer ? burguer.foto: '/img/banner.jpeg'" 
            class="card-img-top"
            style="height: 200px; object-fit: cover"
            />
        </div>

    </div>
</template>

<script>
export default {
    name: "PedidoComponent",
    props: {
        burguer: { type: Object, default:null },

    },
    data() {
        return{
            listaPontosCarne: [],
            listaComplementos: [],
            listaBebidas: [],
            pontoCarneSelecionado: "",
            nomeCliente:"",
            listaComplementosSelecionados: [],
            listaBebidasSelecionadas: [],
        };
    },
    methods: {
        async getTiposPontos() {
            const response = await fetch ("http://localhost:3000/tipos_pontos");
            this.listaPontosCarne = await response.json();
        },
        async getOpcionais() {
            const response = await fetch(" http://localhost:3000/opcionais")
            const opcionais = await response.json();
            this.listaBebidas = opcionais.bebidas;
            this.listaComplementos = opcionais.complemento;

        },
    },
    mounted() {

        this.getTiposPontos();
        this.getOpcionais();
    }
}
</script>