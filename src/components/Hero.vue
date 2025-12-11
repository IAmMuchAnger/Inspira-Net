<script setup></script>

<template>
    <section class="hero">
        <div>
            <h2>Onde a paisagem vira <span>inpiração</span>.</h2>
            <p>Explore paisagens, cores e luzes que inspiram novas histórias através da fotografia.</p>
        </div>
        <img src="../assets/fotografo.png" alt="Imagem meramente Ilustrativa">
    </section>
</template>

<style scoped lang="scss">
    .hero {
        display: flex;
        align-items: center;
        justify-content: space-between;
        margin: 2rem;
        h2 {
            font-size: 3rem;
            color: var(--cor-texto);
            span {
                color: var(--destaque-texto);
            }
        
        }
        p {
            font-size: 1.5rem;
            color: var(--cor-texto);
        }
        img {
            width: 70vh;
        }
    }

@media screen and (max-width: 768px) {
    .hero {
        flex-direction: column-reverse;
        h2 {
            font-size: 2rem;
        }
        p {
            font-size: 1rem;
        }
        img {
            width: 80vw;
        }
    }
}
</style>