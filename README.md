# Portfólio — Pelagio Marrune Raipo

Portfólio pessoal e profissional de **Pelagio Marrune Raipo**, prestador de
serviços técnicos independente, baseado em Pemba, Cabo Delgado, Moçambique.

Website estático, leve e responsivo, construído apenas com **HTML5, CSS3 e
JavaScript** — tudo compactado num único ficheiro `index.html` — pronto para
publicar no **GitHub Pages**.

---

## Estrutura de pastas

```
pelagio-portfolio/
├── index.html          # Página única: HTML + CSS embutido + JavaScript embutido
├── assets/
│   └── favicon.svg     # Ícone do separador do navegador
└── README.md           # Este ficheiro
```

> Todo o CSS está dentro de uma etiqueta `<style>` no `<head>` e todo o
> JavaScript dentro de uma etiqueta `<script>` antes de `</body>`.
> Não são necessários ficheiros externos para o funcionamento do site.

### Secções do website

1. **Início** — apresentação pessoal e botões de contacto.
2. **Serviços** — os 8 serviços prestados, com descrições simples e honestas.
3. **Sobre mim** — apresentação pessoal e cartão de informação rápida.
4. **Competências** — seis categorias de competências com tecnologias e ferramentas.
5. **Experiência e formação** — experiência em assistência informática e formação académica.
6. **Projectos** — projectos pessoais com estado de desenvolvimento.
7. **Contactos** — email, telefone/WhatsApp, LinkedIn, GitHub e localização.

---

## Como ver o website localmente

1. Descarregue ou clone esta pasta para o seu computador.
2. Abra o ficheiro `index.html` com qualquer navegador moderno
   (Chrome, Firefox, Edge).

Não precisa de servidor nem de instalação — é um site estático num único ficheiro.

---

## Como publicar no GitHub Pages

1. Crie uma conta em [github.com](https://github.com) (se ainda não tiver).
2. Crie um novo repositório com o nome:
   ```
   pelagio985.github.io
   ```
   > Use exactamente este formato: `nome-de-utilizador.github.io`
3. Carregue os ficheiros `index.html` e `assets/` para o repositório:
   - através do botão **"uploading an existing file"** no site do GitHub, ou
   - através do Git na linha de comandos.
4. No repositório, vá a **Settings → Pages**.
5. Em **Source**, seleccione a branch `main` e a pasta `/ (root)`, e guarde.
6. Após alguns minutos, o website estará disponível em:
   ```
   https://pelagio985.github.io
   ```

### Actualizar o website

Sempre que quiser alterar algo, edite o `index.html`, faça o *commit* da
alteração e faça *push* para o GitHub. O site será actualizado
automaticamente em alguns minutos.

---

## Como personalizar

- **Textos:** edite directamente o `index.html`.
- **Cores e estilos:** ajuste as variáveis na secção `:root` dentro da
  etiqueta `<style>`, por exemplo `--color-primary`.
- **Imagens dos projectos:** guarde as imagens em `assets/` e substitua os
  blocos `div.project-media.placeholder` no `index.html` por:
  ```html
  <div class="project-media">
    <img src="assets/nome-do-projecto.png" alt="Descrição do projecto">
  </div>
  ```
- **Estado dos projectos:** troque `badge-progress` por `badge-done` quando
  um projecto estiver concluído.

---

## Nota de honestidade

Este portfólio apresenta apenas serviços, competências e experiências reais,
sem exageros comerciais. Os projectos marcados como *"Em desenvolvimento"*
serão actualizados à medida que forem concluídos.
