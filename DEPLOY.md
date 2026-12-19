# Deploy na Vercel

1. Crie um repositório NOVO e vazio no GitHub.
2. Nesta pasta:
   git init -b main
   git add -A
   git commit -m "BetCoin"
   git remote add origin https://github.com/SEU_USUARIO/SEU_REPO.git
   git push -u origin main
3. Confirme que o router foi enviado:  git ls-files src | grep router
4. Na Vercel: Add New > Project > importe o repositório (Root Directory = raiz).
5. Em Environment Variables, copie TODAS as variáveis do arquivo .env
   (VITE_SUPABASE_URL, VITE_SUPABASE_PUBLISHABLE_KEY, VITE_SUPABASE_PROJECT_ID,
    SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY, SUPABASE_PROJECT_ID).
6. Deploy.
