# Karen Cosméticos · Catálogo online

Catálogo digital de uma loja de cosméticos de Ribeirão Preto. O projeto substituiu o catálogo em PDF por um site que a própria dona atualiza pelo celular.

🔗 **Site no ar:** [karencosmeticos.com.br](https://karencosmeticos.com.br)

> O código-fonte é privado por segurança, porque inclui o painel administrativo e dados da loja. Este repositório apresenta o projeto, a arquitetura e as decisões técnicas.

---

## O problema

O catálogo inteiro da loja era um PDF feito no Canva. A cada produto novo ou esgotado, era preciso refazer o arquivo e reenviar para todo mundo no WhatsApp. Quem tinha o PDF antigo continuava vendo preço e estoque errados.

## A solução

- **Vitrine mobile-first** com busca, filtros e sacola de compras
- **Pedido direto no WhatsApp:** a cliente monta a sacola e a mensagem chega pronta para a loja
- **Painel administrativo pelo celular:** a dona cadastra, edita e marca produtos como esgotados, e a mudança aparece na hora para todo mundo
- **Catálogo completo** com foto, preço e disponibilidade de cada produto
- **SEO local** para a loja aparecer nas buscas do Google em Ribeirão Preto

## Stack

| Camada | Tecnologias |
| --- | --- |
| Front-end | HTML, CSS e JavaScript puro, responsivo para celular, tablet e computador |
| Back-end | Supabase: PostgreSQL, Auth e Storage, com Row Level Security (RLS) |
| Hospedagem | Cloudflare Pages e Cloudflare Workers, com HTTPS e domínio próprio |
| Automação | GitHub Actions e Cloudflare Workers: backups diário e semanal e monitoramento de espaço |
| Scripts | Node.js para importar produtos e fotos em lote |

## Arquitetura

```mermaid
flowchart LR
    C["Cliente no celular"] --> S["Site · Cloudflare Pages"]
    S -->|"leitura pública"| DB[("Supabase · PostgreSQL + Storage")]
    S -->|"pedido pronto"| W["WhatsApp da loja"]
    A["Dona da loja · painel"] -->|"login · Supabase Auth"| DB
    B["GitHub Actions + Workers"] -->|"backup e monitoramento"| DB
```

## Segurança e qualidade

- **Row Level Security:** o público só consegue ler o catálogo; apenas a conta da loja pode criar, editar ou excluir produtos
- **Segredos fora do código:** chaves e credenciais ficam em variáveis de ambiente, nunca no repositório
- **Backups automáticos** diários e semanais, com monitoramento do espaço de armazenamento
- **Testes de segurança e de desempenho** antes da publicação
- **PageSpeed (mobile):** 90 em performance, 100 em acessibilidade e 100 em SEO

## Resultado

Pouco depois do lançamento, uma cliente que a loja nunca tinha atendido encontrou o site pelo Google, montou o pedido e enviou tudo pronto pelo WhatsApp. A venda fechou em menos de um minuto.

## Equipe

- **Lorenzo de Souza Machado** · [LinkedIn](https://www.linkedin.com/in/lorenzosouzx/) · [GitHub](https://github.com/lorenzosouzx)
- **Renzo De Carvalho Miranda**
