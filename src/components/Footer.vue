<script setup></script>

<template>
    <footer>
        <section class="coluna">
            <h2>Contatos</h2>
            <p>contato@inspira.com</p>
            <p>Central de Ajuda</p>
            <p>Rio de Janeiro - Brasil</p>
        </section>
        <section class="coluna">
            <h2>Sobre</h2>
            <p>Políticas</p>
            <p>Políticas de Privacidade</p>
            <p>Blog</p>
        </section>
        <section class="coluna">
            <h2>Siga-nos</h2>
            <section class="sociais">
                <img src="../assets/Facebook.png" alt="">
                <img src="../assets/Instagram.png" alt="">
                <img src="../assets/Linkedin.png" alt="">
                <img src="../assets/TwitterBW.png" alt="">
            </section>
        </section>
        <section class="coluna">
            <h2>Assine nossa Newsletter</h2>
            <input type="text" placeholder="seu@email.com">
            <button>Inscrever-se</button>
        </section>
    </footer>
</template>

<style scoped lang="scss">
footer {
    background-color: var(--background-footer);
    display: flex;
    justify-content: space-around;
    padding-top: 2rem;
    padding-bottom: 2rem;
    color: var(--cor-texto);
    .coluna {
        display: block;
        width: 22vw;
        h2 {
            font-size: 1.25rem;
        }
        input {
            width: 22vw;
            padding: 0.5rem;
        }
        button {
            padding: 0.5rem;
            margin-top: 1vw;
            background-color: var(--destaque-texto);
            color: rgb(255, 234, 242);
            border: 0cap;
            border-radius: 6px;
        }
        .sociais {
            img {
            margin: 5px;
            background-color: rgb(255, 255, 255);
            border-radius: 20px;
            padding: 2px;
            }
        }
    }
}

@media screen and (max-width: 768px) {
    footer {
        flex-direction: column;
        .coluna {
            width: 60vw;
            margin-left: 3vw;
            input {
                width: 60vw;
            }
        }
    }
}
</style>