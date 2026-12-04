# P-Language

Repositório de projetos que usam a [linguagem P](https://p-org.github.io/P/) para modelar e verificar sistemas distribuídos.

## Projeto de manufatura

O [projeto da célula de manufatura](Projects/ProjectManufacturingCell2026/) estuda a regulação de uma área de trabalho compartilhada por um braço robótico e um veículo guiado automaticamente (AGV). A área comporta um agente por vez. Antes de entrar para manutenção, um técnico solicita um bloqueio (*lock-out*). O modelo também considera obrigações de trabalho, prazos e sanções.

O risco central ocorre durante a troca das normas de acesso: o coordenador pode declarar a área fechada antes que o controlador tenha aplicado a mudança. Comparamos uma adaptação ingênua com o protocolo `prepare–drain–commit`, que bloqueia novas entradas, espera a área esvaziar e só então confirma o fechamento. O cenário com dois técnicos exige ainda que a área permaneça fechada até a saída do último técnico.

A verificação usa o **P checker** para explorar execuções do modelo e o **PObserve** para verificar logs de execução simulada. Os requisitos, o modelo e os comandos completos estão no [assignment](Projects/ProjectManufacturingCell2026/ASSIGNMENT.md), na [especificação](Projects/ProjectManufacturingCell2026/SPECIFICATION.md) e nas [instruções](Projects/ProjectManufacturingCell2026/ManufacturingCell/INSTRUCTIONS.md).

### Resultados registrados

| Etapa | Resultado | Evidência |
| --- | --- | --- |
| Modelo inicial | A política em duas fases não apresentou bug em 10.000 schedules; a política ingênua produziu um contraexemplo no primeiro schedule da regressão. | [D2](Projects/ProjectManufacturingCell2026/Implementation/evidence/D2.md) |
| Dois técnicos | Antes da correção, o monitor S4 detectou a reabertura da área com uma pessoa dentro após 6 schedules. Após a correção, nenhum bug foi encontrado em 100.000 schedules na configuração testada. | [Execuções D2](Projects/ProjectManufacturingCell2026/Implementation/evidence/D2-runs.md) |
| Logs simulados | O PObserve produziu os 41 vereditos esperados, incluindo violações intencionais, em 16 cenários; 19 testes JUnit passaram. O limite de duração da adaptação foi ajustado para 8 ticks, máximo observado em 6.680 adaptações concluídas. | [Relatório D3](Projects/ProjectManufacturingCell2026/Implementation/evidence/D3/D3_RELATORIO.md) e [resumo](Projects/ProjectManufacturingCell2026/Implementation/evidence/D3/summary.json) |

Esses resultados se limitam às configurações, aos schedules e aos logs sintéticos registrados. Não houve validação em uma célula física; um log finito também não demonstra propriedades de vivacidade ilimitada.

## Conteúdo do repositório

| Pasta | Conteúdo |
| --- | --- |
| [`P-Tutorial/`](P-Tutorial/) | Tutorial desde a instalação, com um primeiro programa cliente-servidor, especificações e uso do checker. |
| [`Projects/ProjectManufacturingCell2026/`](Projects/ProjectManufacturingCell2026/) | Modelo, implementação da equipe, monitores, experimentos e evidências da célula de manufatura. [Assignment](Projects/ProjectManufacturingCell2026/ASSIGNMENT.md). |
| [`Projects/ProjectRobot2026/`](Projects/ProjectRobot2026/) | Projeto de verificação da regulação de uma frota de robôs móveis com P e PObserve. [Assignment](Projects/ProjectRobot2026/ASSIGNMENT.md). |

## Pré-requisitos

- .NET SDK 8.0
- Java 11 ou posterior; a célula de manufatura usa Java 17 ou posterior para o PObserve
- P: `dotnet tool install --global P`

As instruções completas de instalação estão em [`P-Tutorial/README.md`](P-Tutorial/README.md). O pacote PObserve da célula de manufatura usa Gradle 8.x; a geração de logs usa Python 3. As versões usadas nas execuções estão nos relatórios D2 e D3.

## Compilação e verificação

Cada projeto é compilado a partir de sua própria pasta. A partir da raiz do repositório, para começar pelo tutorial:

```powershell
cd P-Tutorial
p compile
p check -tc tcSingleClient -i 100
```

Também a partir da raiz, para executar os testes do modelo inicial da célula de manufatura:

```powershell
cd Projects/ProjectManufacturingCell2026/ManufacturingCell
p compile
p check -tc tcCellTwoPhase -s 10000
p check -tc tcCellNaive -s 10000
```

A implementação com dois técnicos está em [`Implementation/`](Projects/ProjectManufacturingCell2026/Implementation/). Os comandos de reprodução dos resultados D2 e D3 estão nos respectivos [registros de execução](Projects/ProjectManufacturingCell2026/Implementation/evidence/D2-runs.md) e no [guia D3](Projects/ProjectManufacturingCell2026/Implementation/evidence/D3/D3_GUIA.md).
