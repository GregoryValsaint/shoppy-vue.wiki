<template>
    <div>
        <!--        ne doit contenir 1 et 1 seul div global, peut avoir des div à l'interieur-->
        <mon-hello-world>Salut à tous!</mon-hello-world>
        {{ "Salut à tous" | upper }}
        {{ myComputed }}
    </div>
</template>
<script>
    import MonHelloWorld from '@/components/HelloWorld'

    export default {
        // Nom du component (nom du fichier en kebab-case
        name: "home-page",
        // Données internes du component(propriétés)
        // une fonction qui retourne un objet
        data() {
            return {
                key: value,
            }
        },
        // fonction du component qui va faire des choses ou éxecuter des choses
        methods: {
            name() {
                console.log(this.key);
            }
        },
        //propriétées envoyées par le composant parent au moment de l'utilisation
        // je ne dois pas les modifier
        // j'y accède de la même manière que les datas
        props: {
            propName: {
                type: Number,// peut être Array, String, Object...
                default: 0 // valeur par defaut
            },
        },
        //Components externes à utiliser dans mon template
        components: {
            // nom du component dans mon template puis le nom de la variable importée
            MonHelloWorld: MonHelloWorld,
            // on utilise souvent le même nom
            MonHelloWorld: MonHelloWorld,
            // on peut donc le raccourcir comme ça :
            MonHelloWorld,
        },
        //comme des methods mais qui servent comme filtres au moment de l'affichage
        filters: {
            upper: function (value) {
                return value.toUpperCase();
            }
        },
        // c'est une fonction qui va me permettre de faire
        // des traitements sur mes datas ou props avant de les utiliser ailleurs
        // ne prends jamais de paramètres
        // contrairement aux méthodes on peut les afficher directement dans le template
        // on ne doit pas modifier de choses à l'intérieur
        computed: {
            myComputed() {
                return this.key.toUpperCase();
            }
        },
        // watch permet de verifier/écouter les mises à jour des variables de mon composant
        // on peut creer des alertes en déclenchant des fonctions dès qu'une variable est modifié
        watch: {
            data(newValue, oldValue) {
                // nouvelle valeur de la variable et ancienne valeur
            }
        },
        // un composant à un cycle de vie 'lifecycle'
        // mounted est un composant qui est déclenché au moment du déclenchement du composant dans la page
        // on l'appelle event listener
        mounted() {
            // on appele les fonctions à déclencher au montage de la page
        },
        //il existe aussi le created, le updated et le destroyed qui correspondent à des moment du cycle de vie du component vue
        created() {
        },


    }

</script>
<style>

</style>``
