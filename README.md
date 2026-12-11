# MAPP — Mix Analysis & Production Partner

Versão 2.7. Análise de misturas e músicas masterizadas num único HTML autónomo.

## Abrir

1. Descarrega e extrai este repositório.
2. Abre `index.html` no Chrome ou Edge.
3. Seleciona «Mistura sem master» ou «Música masterizada».
4. Carrega a mistura completa. A referência comercial e os stems são opcionais.
5. Clica em «Analisar mistura».

Não requer instalação, servidor, conta, API key ou bibliotecas externas. Os ficheiros de áudio são processados localmente, sem uploads. A compatibilidade dos formatos depende do browser; WAV PCM é recomendado.

## Funcionalidades

- Comparação com referência comercial ou modelo tonal heurístico configurável.
- Energia por banda normalizada pela largura de banda.
- Intervalos, limites, tooltips e destaque de possíveis excessos/carências.
- Análise por blocos de 10 segundos e contraste de nível, timbre e dinâmica entre blocos adjacentes.
- Sample peak, RMS, headroom, crest factor e correlação L/R.
- Recomendações genéricas, independentes do DAW, ajustadas ao estado de masterização.
- Análise de stems com classificação de instrumentos e experiências de EQ.
- Exportação de relatório JSON e PDF diretamente no browser.
- Exportação de preset nativo para ZL Equalizer 2 com o nome do ficheiro de áudio.
- Matriz temporal completa, sem scroll interno, adaptada a ecrãs pequenos.
- Configurações guardadas no browser quando o armazenamento local é permitido.

## Análise fina e EQ dinâmica — v2.7

O mapa musical continua a usar blocos de 10 segundos. Em paralelo, a análise fina acumula potência espectral de observações independentes de 250 ms em janelas sobrepostas de 750 ms. Os excessos precisam de persistir durante o tempo escolhido (0,75 s por defeito; ajustável de 0,5 a 2 s). A sobreposição não é contada como duração extra.

A comparação tonal usa densidade por Hz normalizada por energia, com o mesmo modelo configurável ou a média da referência comercial. São consideradas apenas bandas com pelo menos 1% de energia nas observações relevantes. O gate de atividade é o maior entre −65 dBFS e RMS global menos 40 dB. A análise identifica candidatos a experiências, não defeitos comprovados ou uma separação entre instrumentos.

### Exportar um preset

1. Carrega e analisa o WAV da mistura completa.
2. No painel «Preset / ZL Equalizer 2», mantém «Dinâmico · análise fina» ou escolhe «Estático · balanço médio».
3. Revê frequências, Q, base/alvo, threshold e ataque/release no painel. Ajustar perfil, tolerância e persistência recalcula as sugestões sem voltar a carregar o áudio.
4. Clica em «Exportar preset ZL EQ2».
5. Para `A Minha Música.wav`, o preset dinâmico chama-se `A Minha Música - MAPP ZL EQ2 Dynamic.json`. Caracteres inválidos são substituídos.
6. No gestor de presets do ZL Equalizer 2, usa o ícone de pasta para revelar a localização dos presets. Cria uma subpasta/grupo `MAPP`, copia o JSON para lá, fecha e reabre o painel e seleciona o preset. Usa o gestor do plugin, não o importador genérico do DAW.

### O que o preset dinâmico faz

- Até quatro bandas bell/Peak estéreo, com **base a 0 dB** e alvo de corte limitado a −2 dB para mistura sem master ou −1,5 dB para masterizada.
- Sem boosts. O modo estático continua disponível, com pequenos reforços opcionais.
- Threshold absoluto de partida estimado pelo RMS de um passa-banda aproximado de segunda ordem, com soma energética estéreo. Não é uma medição certificada nem uma reprodução exata do detetor interno do ZL.
- Knee ±3 dB; RMS de 20 ms; sem aprendizagem automática, modo relativo, auto gain ou sidechain externo.
- Ataque inicial: 150 ms abaixo de 250 Hz; 80 ms entre 250 Hz e 2 kHz; 40 ms acima de 2 kHz. Release: 400, 250 e 180 ms, respetivamente. São pontos de partida, não valores universais.
- Se os níveis da banda não distinguirem bem as ocorrências do resto da música, o painel assinala «threshold a confirmar». Se não houver candidatos, o preset é neutro.

O ZL reage **continuamente ao sinal**, não aos timestamps da MAPP. Uma banda dinâmica selecionada por um excesso persistente também pode atuar noutros momentos com nível semelhante, incluindo transientes breves. A MAPP não promete que todos os ataques sejam preservados. Confirma o threshold no plugin e reanalisa se alterares o ganho de entrada; o threshold absoluto depende desse ganho. A banda escolhida pode justificar EQ estática ou nenhuma alteração, dependendo da intenção musical.

O preset é global e mono/estéreo, não um preset por stem nem automação por intervalos. Para correções temporais exatas, usa automação no DAW. Não recupera transientes já limitados. Usa uma instância nova do ZL: o ficheiro substitui todas as 24 bandas e define o estado da dinâmica.

### Verificação

Formato nativo implementado contra **ZL Equalizer 2, versão 1.4.1**. Testes incluíram parâmetros/estado no binário VST3 oficial, resposta neutra e estática, sinal abaixo do threshold, atenuação sustentada limitada, ataque menos intenso no início de um evento breve e recuperação após release. A análise fina foi testada com um excesso contínuo de 2 s e um evento de 80 ms: só o excesso persistente gerou uma banda. A navegação pelo gestor gráfico de presets não foi automatizada.

Os relatórios JSON e PDF incluem a análise/sugestões pertinentes. O JSON do preset é diferente do relatório JSON.

Fontes técnicas:

- [Manual do ZL Equalizer 2](https://zl-audio.github.io/plugins/zlequalizer2/manual/)
- [Formato JSON — release 1.4.1](https://github.com/ZL-Audio/ZLEqualizer/blob/1.4.1/source/panel/preset_browser/preset_json.cpp)
- [Parâmetros — release 1.4.1](https://github.com/ZL-Audio/ZLEqualizer/blob/1.4.1/source/zlp/zlp_definitions.hpp)
- [Detetor dinâmico — release 1.4.1](https://github.com/ZL-Audio/ZLEqualizer/blob/1.4.1/source/dsp/filter/dynamic_filter/dynamic_side_handler.hpp)

O plugin é obtido separadamente. Este pacote não inclui binários nem código do ZL Equalizer. Compara sempre em bypass ao mesmo volume percebido e verifica os picos depois do EQ.

## Exportar áudio para análise

A mistura completa é obrigatória. Exporta os stems com o mesmo início, duração e níveis relativos da mistura. O alinhamento temporal e a correspondência com a mistura não são verificados automaticamente; buses partilhados e cancelamentos de fase podem alterar a soma.

## Interpretar os resultados

As recomendações são heurísticas para orientar experiências, não correções automáticas ou diagnósticos definitivos. As bandas tonais são normalizadas pela energia de cada ficheiro/bloco; diferenças de nível RMS são apresentadas separadamente. Com referência comercial, cada bloco é comparado com a média da referência inteira, sem alinhamento de secções musicais.

Os limites e perfis não constituem uma curva ideal universal de mistura nem implementam as curvas ISO 226. Mudanças entre versos, refrões, pausas e instrumentações podem ser intencionais. Mantém os mesmos critérios e o mesmo início de exportação ao comparar novas versões.

Headroom de sample peak = 0 − pico em dBFS. Baixar o ganho cria margem, mas não recupera transientes já limitados. Crest factor baixo pode resultar de compressão, limitação, distorção ou som sustentado; não prova que o áudio está esmagado. As medições não permitem determinar se uma gravação é acústica ou natural.

## Limitações de medição

- LUFS e true peak não são medidos. RMS não substitui loudness integrado.
- A variação RMS P95–P10 apresentada não é LRA.
- A análise espectral amostra até 180 janelas por análise; pode não detetar todos os eventos breves.
- Os stems indicam energia individual, não causalidade ou o efeito exato da soma.
- Áudio digital não determina o SPL de reprodução, exposição ou limiares de dor. É necessária calibração do sistema e medição SPL adequada.
- Blocos silenciosos ou muito curtos podem não permitir uma apreciação fiável.

Confirma sempre de ouvido e usa medidores dedicados para medições de entrega.

## Conteúdo do repositório

- `index.html`: aplicação autónoma MAPP v2.7, incluindo estilos, análise e exportadores.
- `README.md`: instruções e limitações.

Não são necessários ficheiros de áudio, versões anteriores ou ferramentas de desenvolvimento para utilizar a aplicação.

## Privacidade

Nada do que crias é enviado para servidores: os dados ficam no teu browser. Política de privacidade: <https://dferreiramarques.github.io/MAPP/privacy.html>

## Licença

Este pacote não inclui uma licença de utilização ou distribuição. O titular deverá escolher e acrescentar a licença antes de disponibilizar permissões de reutilização.
