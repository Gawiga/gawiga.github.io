---
layout: post
title: "Hospedando APIs"
date: 2026-12-22
image: '/assets/img/'
permalink: /blog/hospedar-pocketbase
lang: pt
translation_key: /blog/hospedar-pocketbase
translation_url: /en/blog/hosting-apis
description: Como criar seu webapp de graça hoje (parte 2)
---

# Como hospedar seu próprio sistema de graça (Parte 2)

Desde que comecei a mexer com Excel na minha adolescência e entendi o poder do VBA na criação de sistemas, sempre busquei a melhor forma de criar sistemas pessoais. Aliás, tenho uma planilha financeira que uso **desde 2013** com todos os meus gastos do mês. Claro, ela não é a mesma — foi evoluindo com o tempo e hoje está no Google Sheets, fazendo o básico bem feito e se adaptando à minha rotina.

[No começo do ano](https://www.gawiga.com/blog/orquestrando-agentes), fiz um sistema para a minha esposa com a seguinte *stack*:

* **Frontend:** Svelte + Astro
* **Backend:** PocketBase com SQLite integrado

Para ela, está funcionando super bem: novas *features* foram incluídas e alguns *bugs* corrigidos, tudo com o uso da IA. Sendo bem sincero, foi tudo feito no **VS Code** com **Copilot** (no modo *free*) e **Antigravity** ocasionalmente.

## Migrando do Home Server para o Fly.io

Eu tinha hospedado o PocketBase no meu *home server*, conforme disse na parte 1, mas meu notebook antigo começou com algumas falhas no *cooler* e iniciei o processo de desativá-lo. Procurando algum lugar para hospedar, no fim optei por usar o **Fly.io**, aproveitando o *free tier* de **US$ 5 mensais**.

Instalei a CLI do Fly no WSL2, fiz a publicação do `Dockerfile` e pronto. 

> Como o Fly.io usa o **Firecracker**, o *cold boot* é feito na hora, o que reduz muito o custo. Para ter ideia, dentro do *free tier* de 5 "doletas", gastei cerca de **US$ 0,22** esse mês com **3 máquinas rodando**.

---

## Conclusão e previsões

Minha análise é a seguinte: criar um sistema simples com um escopo definido é um problema que já está resolvido; o valor, nesse caso, agora está no **suporte**. Já adicionar novas *features* aos sistemas existentes é algo que ainda demanda uma **visão sistêmica**. Essa visão depende cada vez mais dos desejos dos *stakeholders* e menos da limitação técnica dos programadores.

Do lado técnico, vejo valor nas práticas que sustentam esses novos sistemas:

1. **Confiabilidade**
2. **Segurança**
3. **Excelência operacional**

Estou apenas repetindo aqui algo que a AWS já advogava lá atrás, no início da *cloud*, no [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/definitions.html).

O desafio é conciliar isso com as novas *features* que irão surgir através da IA assistida. Haverá um aumento da complexidade nos sistemas ao adicioná-las, gerando assim mais **débito cognitivo**, dada a velocidade da geração do novo código que sustenta essas *features*.

Por fim, depois de terra, água, energia e internet, a IA é a mais nova camada de infraestrutura. O que vamos construir em cima dela? A ver.

---

### Referências
* [Orquestrando agentes (Blog)](https://www.gawiga.com/blog/orquestrando-agentes)
* [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/definitions.html)
