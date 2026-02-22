# 🚀 Como Compilar o APK usando GitHub Actions

## Passo 1: Criar uma Conta GitHub (Grátis)

1. Acesse: https://github.com
2. Clique em "Sign up"
3. Preencha os dados e confirme o email

## Passo 2: Criar um Repositório

1. Clique em "New repository"
2. Nome: `poker-gto-android`
3. Descrição: `App Android Poker GTO`
4. Selecione "Public"
5. Clique em "Create repository"

## Passo 3: Fazer Upload dos Arquivos

### Opção A: Via GitHub Web (Mais Fácil)

1. Na página do repositório, clique em "Add file" → "Upload files"
2. Arraste os arquivos do projeto para a área
3. Clique em "Commit changes"

### Opção B: Via Git (Linha de Comando)

```bash
git clone https://github.com/SEU_USUARIO/poker-gto-android.git
cd poker-gto-android
# Copie todos os arquivos do projeto aqui
git add .
git commit -m "Initial commit"
git push
```

## Passo 4: Aguardar Compilação

1. Clique na aba **"Actions"** no repositório
2. Você verá o workflow "Build APK" executando
3. Aguarde até aparecer ✅ (verde)
4. Isso leva 5-10 minutos

## Passo 5: Baixar o APK

1. Clique no workflow que terminou (com ✅)
2. Role para baixo até "Artifacts"
3. Clique em "app-debug"
4. O arquivo `app-debug.apk` será baixado

## Passo 6: Instalar no Celular

1. Copie o arquivo `app-debug.apk` para seu celular (via USB ou email)
2. Abra o arquivo no celular
3. Clique em "Instalar"
4. Pronto! 🎉

## ❓ Troubleshooting

**"Build failed"**
- Clique no workflow e veja os logs
- Se o erro for de Gradle, me avise

**"Artifacts não aparece"**
- Aguarde 2-3 minutos a mais
- Recarregue a página

**Não consegue fazer upload**
- Use a opção "Add file" → "Create new file"
- Copie o conteúdo de cada arquivo

## 📞 Precisa de Ajuda?

Se tiver dúvidas em qualquer passo, me avise! 💪
