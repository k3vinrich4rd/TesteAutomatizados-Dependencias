# TDD e Java: testes com JUnit (dependências)
> 📘 Repositório de estudo · curso TDD e Java: testes automatizados com JUnit · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Repositório criado para executar conhecimentos sobre testes automatizados

curso base:
  * TDD e Java: testes automatizados com JUnit

## O que pratiquei aqui
- TDD sobre regras de funcionário: `BonusService` e `ReajusteService`
- Enum `DesempenhoEnum` definindo os percentuais de reajuste
- 7 testes JUnit 5 (`BonusServiceTest`, `ReajusteServiceServiceTest`)

## Stack
- Java 11 · JUnit Jupiter 5.7.0 · Maven (sem Spring)

## Como rodar
Maven (sem wrapper no repositório):
```bash
mvn test
```

## Por onde começar a ler
- [`src/main/java/br/com/alura/tdd/service/BonusService.java`](src/main/java/br/com/alura/tdd/service/BonusService.java) — regra de bônus
- [`src/main/java/br/com/alura/tdd/service/ReajusteService.java`](src/main/java/br/com/alura/tdd/service/ReajusteService.java) — regra de reajuste
- [`src/test/java/br/com/alura/tdd/service/BonusServiceTest.java`](src/test/java/br/com/alura/tdd/service/BonusServiceTest.java) — testes

## O que eu faria diferente hoje
- Usar `@ParameterizedTest` e AssertJ, e medir cobertura com JaCoCo.
- Subir para Java 21 e JUnit 5.10+.
