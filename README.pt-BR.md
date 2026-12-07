# Strings Chase — Cordas Partidas

Vertical slice em Godot de um jogo de ação 2D no universo Strings. Ondra enfrenta o Cão-Fuso nas Ruínas Desfiadas.

## Escopo atual

Movimentação, corrida, salto variável, queda, esquiva, combo de dois golpes, ataque aéreo, especial, hitbox/hurtbox, hit-stop, knockback, dano, morte, patrulha e telegrafia do inimigo, HUD, efeitos, paralaxe e iluminação. É uma fase com um inimigo; progressão e salvamento ainda não existem.

## Executar e testar

Abra game/ no Godot 4.7.1. Para obter os assets grandes do repositório e executar os testes:

    git lfs pull
    godot --headless --path game -s res://tests/test_gameplay.gd

Auditoria de 07/12/2026: 30 passaram, 0 falharam após a importação dos recursos.

## Desenvolvimento assistido por IA

O uso de agentes foi limitado a ciclos verificáveis: entender o contrato da vertical slice, manter as regras de movimento e combate explícitas, executar a suíte headless e registrar limites sem inventar fases ou sistemas ainda ausentes. O resultado comprovado é a suíte de 30 testes; não há alegação de progressão, save ou validação em dispositivo.
