# Meu Banco de Horas

[Abrir o portal](https://meubancodehoras.github.io/)

O Meu Banco de Horas ajuda você a conferir seu espelho de ponto. Ele mostra em quais dias houve atraso, quanto tempo você compensou e qual saldo ficou no fim do dia, do período e do semestre. Se você trabalha em mais de uma empresa, pode acompanhar cada jornada separadamente na mesma conta.

**O portal está em teste.** O envio de links de acesso está limitado aos endereços autorizados pelo serviço de e-mail do Supabase. Use dados fictícios nesta fase. Os cálculos são estimativas para conferência pessoal. Para confirmar pagamentos ou descontos, consulte o espelho oficial e as regras da empresa.

## Como começar

1. Clique em **Criar conta** no primeiro acesso. Se já tiver conta, informe seu e-mail e clique em **Enviar link de acesso**.
2. Abra a mensagem do Supabase. Confirme o cadastro ou clique em **Sign in** para entrar diretamente. O link é de uso único. Não o compartilhe.
3. Cadastre a empresa. Em **Jornada**, defina a entrada, a saída e a duração do almoço. Você pode almoçar em horários diferentes a cada dia.
4. Clique em **Importar espelho**. Confira as datas, dê um nome à guia se quiser e revise as marcações antes de salvar. Também é possível adicionar dias manualmente.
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

Cada importação cria uma guia. Uma empresa não pode ter dois períodos sobrepostos. **Resumo geral** mostra o semestre atual e o histórico dos demais semestres. Em **Configurar fechamento**, escolha o dia de corte de junho e dezembro. Para ciclos do dia 16 ao dia 15, escolha 15.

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
