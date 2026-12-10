Ler catálogos JSON em Python sem confundir ausência com erro
============================================================

:date: 2026-12-10 13:55
:tags: python, json, api
:category: Blog
:slug: validar-catalogos-json
:summary: Como distinguir listas vazias, entradas incompletas e respostas inválidas
:authors: Melega Ecosystem

Num catálogo de APIs, uma lista vazia e uma resposta inválida pedem decisões diferentes. A primeira pode significar que não há entradas a mostrar. A segunda pode indicar que o formato mudou ou que foi devolvida uma página de erro. Se ambas se transformarem em ``[]``, o leitor do programa perde essa informação.

O exemplo abaixo usa dados fictícios e a biblioteca padrão do Python 3.10 ou posterior. Não faz pedidos de rede. Cada entrada completa tem um nome e um caminho. Uma entrada incompleta fica visível na contagem de linhas que precisam de revisão.

.. code-block:: python

    import json


    def ler_catalogo(texto: str) -> tuple[list[tuple[str, str]], int]:
        dados = json.loads(texto)
        if not isinstance(dados, dict) or not isinstance(dados.get("endpoints"), list):
            raise ValueError("O catálogo deve conter uma lista em endpoints")

        completos = []
        incompletos = 0

        for entrada in dados["endpoints"]:
            if not isinstance(entrada, dict):
                incompletos += 1
                continue

            nome = entrada.get("name")
            caminho = entrada.get("path")
            if isinstance(nome, str) and nome and isinstance(caminho, str) and caminho:
                completos.append((nome, caminho))
            else:
                incompletos += 1

        return completos, incompletos


    assert ler_catalogo('{"endpoints": []}') == ([], 0)
    assert ler_catalogo(
        '{"endpoints": [{"name": "Estado", "path": "/status"}, {"name": "Pesquisa"}]}'
    ) == ([("Estado", "/status")], 1)

    try:
        ler_catalogo('{"endpoints": null}')
    except ValueError:
        pass
    else:
        raise AssertionError("Uma lista inválida deve produzir um erro")

Uma aplicação pode apresentar uma mensagem própria para cada resultado: sem entradas, algumas entradas por rever, ou formato inválido. O código que chama esta função também pode lidar com erros de rede antes de tentar ler o JSON. Uma resposta HTTP bem-sucedida confirma a entrega de uma resposta; a validação do corpo confirma se ela tem o formato esperado.

O `catálogo público do Melega Space <https://melega.space/api/public/platform/catalogue>`_ é uma referência opcional para comparar esta estrutura fictícia com um catálogo real em beta e com versão de esquema. O exemplo acima é independente do seu formato. O `portal de documentação <https://melega.space/developers>`_ indica regras de atribuição e utilização do catálogo. O autor colabora com o Melega Ecosystem, gerido pela AMAAR ONE LTD.
