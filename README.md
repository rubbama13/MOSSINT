He purgado historial por datos sensibles; borra tu clon local y vuelve a clonar” y proporciona pasos:

# para colaboradores
git fetch origin
git reset --hard origin/main
# o simplemente:
rm -rf local-repo && git clone <url>
