# Sellomnia

Sellomnia is an ERP for sellers on Mercado Libre. This plugin connects your own Sellomnia account, so that you can ask for work on your products in your own words, in any language.

[English](#what-it-does) · [Português](#português) · [简体中文](#简体中文)

## What it does

| Skill | What it is for | Ask for example |
| --- | --- | --- |
| `collect-to-listing` | Claims collected products into your stores, completes the drafts and publishes them | "Publish the products I collected yesterday in my Brazilian store" |
| `bulk-price-and-stock` | Changes prices and stock of many published listings, pauses and reactivates them | "Restock every listing with fewer than 5 units to 50" |
| `edit-listing-content` | Corrects options, seller SKUs, barcodes, brand and pictures of published listings | "Fill in the missing seller SKUs from this list" |
| `localize-listing-text` | Writes titles and descriptions in Brazilian Portuguese or Spanish | "Translate the titles of my drafts into Portuguese" |

## Install

In Claude Code, run this command, then `/mcp` to sign in to Sellomnia:

```
/plugin install sellomnia --marketplace SellOmnia/sellomnia-plugin
```

## Before you start

You need a Sellomnia account with a Mercado Libre store connected to it. When you connect the plugin, your browser opens Sellomnia: sign in, choose what the assistant may do, and select **Allow**. You can stop the connection in Sellomnia at any time.

Changes are saved at once. Published listings and changes to them are live on Mercado Libre right away. Sellomnia keeps a history of the changes with the old values for 90 days. The plugin cannot close or delete listings, add new pictures or handle orders.

## Data

The plugin contains only instructions and the address of the Sellomnia server, `https://app.sellomnia.com/mcp`. It runs no code on your computer and contains no credentials. The assistant sends the search words, product ids and new values it needs for a task to that server, and receives the product, draft, listing and store data that your Sellomnia account may see. Sellomnia passes changes to your listings on to Mercado Libre.

[Privacy policy](https://sellomnia.com/en/privacy-policy/) · [Terms of service](https://sellomnia.com/en/terms-of-service/) · [Help](https://sellomnia.com/en/help/connect-ai-app/) · support@sellomnia.com

Sellomnia is an independent product and is not made or endorsed by Mercado Libre.

## Português

O Sellomnia é um ERP para quem vende no Mercado Livre. Este plugin conecta a sua conta do Sellomnia ao app de IA que você usa. Você pode pedir em português:

- "Publique na minha loja os produtos que coletei ontem"
- "Aumente em 5% o preço de todos os anúncios da loja"
- "Coloque o SKU que está faltando nestes anúncios"
- "Traduza os títulos dos meus rascunhos para o português"

Para instalar no Claude Code, execute este comando e depois `/mcp` para entrar no Sellomnia:

```
/plugin install sellomnia --marketplace SellOmnia/sellomnia-plugin
```

Para começar, você precisa de uma conta do Sellomnia com uma loja do Mercado Livre conectada. Ao conectar, o navegador abre o Sellomnia: entre, escolha o que ele pode fazer e clique em **Permitir**. As alterações são salvas na hora, e as dos anúncios publicados já valem no Mercado Livre. O histórico guarda os valores anteriores por 90 dias.

[Política de privacidade](https://sellomnia.com/pt-br/privacy-policy/) · [Ajuda](https://sellomnia.com/pt-br/help/conectar-app-de-ia/)

## 简体中文

Sellomnia 是给美客多卖家用的 ERP。这个插件把您自己的 Sellomnia 账号接到您在用的 AI 软件上，用中文说就行：

- “把昨天采集的商品上架到我的巴西店”
- “库存低于 5 件的都补到 50 件”
- “按这份表把在线产品的商家 SKU 补上”
- “把草稿的标题翻译成葡萄牙语”

在 Claude Code 里安装：输入下面的命令，再输入 `/mcp` 登录 Sellomnia。

```
/plugin install sellomnia --marketplace SellOmnia/sellomnia-plugin
```

开始之前，要有 Sellomnia 账号，并且已经授权美客多店铺。连接时浏览器会打开 Sellomnia，登录后勾选允许 AI 做的事，再点**允许**。修改会马上保存，在线产品的修改会马上在美客多生效，旧值在改动记录里保留 90 天。

[隐私政策](https://sellomnia.com/zh-cn/privacy-policy/) · [帮助](https://sellomnia.com/zh-cn/help/connect-ai-app/)
