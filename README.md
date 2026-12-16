# Meu Banco de Horas

[Abrir o portal](https://meubancodehoras.github.io/)

O Meu Banco de Horas ajuda você a conferir seu espelho de ponto. Ele mostra em quais dias houve atraso, quanto tempo você compensou e qual saldo ficou no fim do dia, do período e do semestre. Se você trabalha em mais de uma empresa, pode acompanhar cada jornada separadamente na mesma conta.

**O portal está em teste.** O acesso é exclusivo pelo Google. Use dados fictícios nesta fase. Os cálculos são estimativas para conferência pessoal. Para confirmar pagamentos ou descontos, consulte o espelho oficial e as regras da empresa.

## Registro sem PDF

- **Registrar ponto** usa a hora local do aparelho no momento da confirmação. Confira a empresa ativa. São permitidas até seis marcações em ordem crescente no mesmo dia. Dias com uma, duas, três ou cinco batidas ficam em revisão, fora dos totais. Se necessário, use o lápis para ajustar o tipo do dia e o intervalo de almoço.
- **Criar período** abre uma tabela com até 366 dias. Digite 0730 ou 07:30 e avance com Tab ou Enter. As alterações válidas são salvas ao sair de cada célula. Confira a indicação de salvamento na nuvem antes de fechar a página. Para continuar depois, selecione a guia e clique em **Preencher tabela**.
- Dias vazios não geram débitos. Férias e atestados têm saldo zero. Evite informações médicas nas observações. Se registrar hoje antes de criar o período, a guia avulsa sem nome será incorporada ao intervalo que incluir essa data.

## Como começar

1. Clique em **Entrar com Google** e selecione sua conta. O cadastro acontece no primeiro acesso.
2. Se já usava o portal, escolha o mesmo e-mail para acessar seus registros. O portal usa o perfil básico e o e-mail, sem acesso a mensagens do Gmail ou ao Google Drive.
3. Cadastre a empresa. Em **Jornada**, defina a entrada, a saída e a duração do almoço. Você pode almoçar em horários diferentes a cada dia.
4. Escolha **Registrar ponto**, **Criar período** ou **Importar espelho**. Você também pode adicionar um dia isolado.
5. Selecione a guia do período e use **Atenção** para encontrar pendências. Clique no lápis para corrigir horários, identificar feriados ou registrar uma observação.
6. Aguarde **Salvo na nuvem**. Para guardar uma cópia, use **Exportar CSV** na guia desejada.

## Como ler os saldos

Imagine que sua jornada seja das 07:30 às 17:30, com uma hora de almoço. Você chegou às 08:00, fez uma hora de almoço e saiu às 18:30.

| Atraso | Extra do dia | Compensado | Saldo final |
| --- | --- | --- | --- |
| 00:30 | 01:00 | 00:30 | +00:30 |

Dos 60 minutos após a saída prevista, 30 cobriram o atraso e 30 ficaram de crédito. A coluna **Compensado** mostra a parte já usada para cobrir o atraso. Ela não é descontada novamente.

- **Atraso** soma a entrada tardia, o excesso de almoço e a pausa adicional quando há três pares de batidas.
- **Extra do dia** inclui o tempo após a saída prevista. Em **Jornada**, você pode incluir também a entrada antecipada e o almoço mais curto.
- **Saldo final** é a extra do dia menos os atrasos e as saídas antecipadas.
- Em feriados, o tempo trabalhado conta como extra simples. Dias marcados como compensados, descanso semanal, abonados ou em revisão ficam fora do saldo. Após corrigir uma batida ausente, altere o tipo do dia para **Normal**.

## Períodos e fechamento semestral

A importação cria uma guia ou preenche datas livres dentro de uma guia existente. Se alguma data já tiver um lançamento, a importação inteira será interrompida para revisão. Uma empresa não pode ter dois períodos sobrepostos. **Resumo geral** mostra o semestre atual e o histórico dos demais semestres. Em **Configurar fechamento**, escolha o dia de corte de junho e dezembro. Para ciclos do dia 16 ao dia 15, escolha 15.

O semestre seguinte começa em zero. O histórico mostra o saldo anterior e uma estimativa das horas positivas a receber, sem verificar se a empresa já pagou. Preserve as guias antigas. Excluir um período também retira seus registros do histórico.

## Arquivos aceitos

O portal lê PDF com texto selecionável, a primeira aba de arquivos XLSX, CSV, TXT e texto colado. O limite é de 10 MB por arquivo e 60 páginas por PDF. Imagens e PDFs digitalizados sem texto não têm leitura automática.

Para texto simples, use uma data por linha e quatro ou seis horários em ordem, sem totais de jornada.

```text
01/12/2026 08:00 12:00 13:00 18:30
02/12/2026 07:30 12:15 13:15 15:00 15:20 17:50
```

Com seis horários, confira qual intervalo foi o almoço. O portal considera jornadas que começam e terminam no mesmo dia.

## Privacidade e sessão

O navegador lê o arquivo original. Ao salvar, o portal envia ao Supabase os dados da empresa, horários, períodos, configurações e observações. Cada conta tem seus próprios registros, mesmo quando duas pessoas usam o mesmo nome de empresa. Administradores do banco têm acesso técnico aos dados.

Evite informações médicas, CPF ou outros dados sensíveis nas observações. Guarde os arquivos exportados em local privado e nunca envie espelhos, credenciais ou links de acesso para o repositório público.

O contador no topo mostra quanto falta para a sessão desta aba encerrar por inatividade. Interagir com a página reinicia os cinco minutos. Em computador compartilhado, clique em **Sair** antes de se afastar. Mudanças ainda não salvas podem ser perdidas.

## Suporte

[Escreva para o suporte](mailto:suporte-meubancodehoras@googlegroups.com). Evite dados pessoais e anexos.
