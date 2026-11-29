<script setup lang="ts">
import { ref } from 'vue'
import AppCabecalho from '@/components/AppCabecalho.vue'
import ConsultaFormulario from '@/components/ConsultaFormulario.vue'
import RespostaPainel from '@/components/RespostaPainel.vue'
import { useConsulta } from '@/composables/useConsulta'
import { useStatusApi } from '@/composables/useStatusApi'

const EXEMPLOS = [
  'Qual o prazo para desistir de uma compra feita pela internet?',
  'O produto apresentou defeito na garantia. Quais são meus direitos?',
  'Fui cobrado por um valor que não devia. Tenho direito à devolução em dobro?',
  'A loja pode se recusar a trocar um produto com vício oculto?',
]

const pergunta = ref('')
const { status } = useStatusApi()
const { estado, carregando, perguntaEnviada, resultado, erro, duracaoMs, consultar, cancelar } = useConsulta()

function tentarNovamente(): void {
  consultar(perguntaEnviada.value)
}
</script>

<template>
  <div class="pagina">
    <AppCabecalho :status="status" />

    <main class="conteudo">
      <aside class="coluna-consulta">
        <div class="coluna-consulta__fixa">
          <p class="rotulo">Código de Defesa do Consumidor</p>
          <h1 class="titulo">Pergunte à lei, <em>não</em> a um palpite.</h1>
          <p class="subtitulo">
            Cada resposta é construída apenas com os artigos do CDC recuperados para a sua dúvida, e as fontes
            ficam logo abaixo para você conferir.
          </p>

          <ConsultaFormulario
            v-model="pergunta"
            :carregando="carregando"
            :exemplos="EXEMPLOS"
            @enviar="consultar"
            @cancelar="cancelar"
          />
        </div>
      </aside>

      <div class="coluna-resposta">
        <RespostaPainel
          :estado="estado"
          :pergunta="perguntaEnviada"
          :resultado="resultado"
          :erro="erro"
          :duracao-ms="duracaoMs"
          @tentar-novamente="tentarNovamente"
        />
      </div>
    </main>

    <footer class="rodape">
      <p class="rotulo">Conteúdo informativo. Não substitui a orientação de um advogado ou do Procon.</p>
      <a
        href="https://github.com/leofevife"
        target="_blank"
        rel="noopener noreferrer"
        class="rodape__badge rotulo"
        aria-label="Acessar GitHub de leofevife"
      >
        <svg class="rodape__icone" viewBox="0 0 16 16" aria-hidden="true">
          <path
            fill="currentColor"
            d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z"
          />
        </svg>
        <span>GitHub · @leofevife</span>
      </a>
    </footer>
  </div>
</template>

<style scoped>
.pagina {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  max-width: var(--largura-max);
  margin: 0 auto;
  padding-inline: var(--margem);
}

.conteudo {
  flex: 1;
  display: grid;
  grid-template-columns: minmax(0, 5fr) minmax(0, 7fr);
}

.coluna-consulta {
  padding: clamp(2rem, 5vw, 4rem) clamp(2rem, 4vw, 4rem) 3rem 0;
}

.coluna-consulta__fixa {
  position: sticky;
  top: 2rem;
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.titulo {
  font-family: var(--fonte-serifa);
  font-weight: 400;
  font-size: clamp(2.25rem, 4.2vw, 3.5rem);
  line-height: 1.02;
  letter-spacing: -0.025em;
  text-wrap: balance;
}

.titulo em {
  color: var(--acento);
}

.subtitulo {
  max-width: 34rem;
  margin-bottom: 1rem;
  color: var(--tinta-2);
  text-wrap: pretty;
}

.coluna-resposta {
  padding: clamp(2rem, 5vw, 4rem) 0 4rem clamp(2rem, 4vw, 4rem);
  border-left: 1px solid var(--linha);
}

.rodape {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem 2rem;
  padding-block: 1.25rem;
  border-top: 1px solid var(--linha);
}

.rodape__badge {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  padding: 0.35rem 0.65rem;
  border: 1px solid var(--linha);
  border-radius: var(--raio);
  background: var(--papel-2);
  color: var(--tinta-2);
  text-decoration: none;
  transition:
    background-color var(--duracao) var(--curva),
    border-color var(--duracao) var(--curva),
    color var(--duracao) var(--curva);
}

.rodape__badge:hover {
  background: var(--tinta);
  border-color: var(--linha-forte);
  color: var(--papel);
}

.rodape__icone {
  width: 0.875rem;
  height: 0.875rem;
  flex-shrink: 0;
}

@media (max-width: 960px) {
  .conteudo {
    grid-template-columns: minmax(0, 1fr);
  }

  .coluna-consulta {
    padding-right: 0;
  }

  .coluna-consulta__fixa {
    position: static;
  }

  .coluna-resposta {
    padding-left: 0;
    border-left: 0;
    border-top: 1px solid var(--linha);
  }
}
</style>

