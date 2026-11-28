# Taurus Fit Santos

Site institucional da Taurus Fit, com identidade preta e verde, mascotes personalizados, planos e grade de aulas coletivas.

## Abrir localmente

O projeto usa HTML, CSS e JavaScript, sem instalação de dependências ou etapa de compilação.

Na pasta do projeto, execute:

```sh
python -m http.server 8080
```

Abra `http://localhost:8080` no navegador.

## Arquivos

- `index.html`: conteúdo, planos, grade de aulas e links de contato.
- `styles.css`: estilos e animações da página.
- `refinements.css`: composição da abertura, botões e seções institucionais.
- `schedule.css`: estilos da grade de aulas.
- `client-updates.css`: ajustes de hierarquia da abertura, vídeo e observação de matrícula.
- `app.js`: navegação, animações e seleção dos dias.
- `assets/`: logo, mascotes e fotografia da academia.

## Publicação

Publique o conteúdo desta pasta em uma hospedagem de arquivos estáticos. O arquivo de entrada é `index.html`.

## Conteúdo

A grade inclui aulas de segunda a sábado. Os horários, modalidades e professores estão no HTML; a navegação por dias é controlada pelo JavaScript.

Planos cadastrados: Mensal de R$ 159,90, Fidelidade de R$ 139,90 e Anual em 12 parcelas de R$ 99,90.

Os botões de contato e matrícula abrem o WhatsApp da Taurus Fit, com mensagens específicas para cada plano. Os links próprios de Instagram, e-mail e Google Maps permanecem disponíveis.

O vídeo institucional fica em `assets/taurus-historia.mp4`, com uma capa em `assets/taurus-historia-poster.jpg`. Ele usa controles nativos, reprodução inline no celular e carregamento sob demanda.

O plano Mensal informa a cobrança de taxa de matrícula. Nenhum valor de taxa foi informado ou incluído.

### Vídeo do espaço de bem-estar

A seção exibe a prévia do segundo player em formato vertical 9:16, com capa provisória e a indicação "Vídeo em breve". O texto fica ao lado do vídeo no computador e acima dele no celular, integrado ao bloco de bem-estar.

Quando o arquivo chegar, salve-o em `assets/` e preencha `data-video-src` no elemento `#wellness-space-video` de `index.html`. A capa pode ser informada em `data-video-poster`. A indicação de espera será removida automaticamente, preservando os controles, a reprodução inline, o enquadramento 9:16 e o carregamento sob demanda.
