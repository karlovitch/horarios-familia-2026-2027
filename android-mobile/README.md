# Horários Família — Smartphone Android

Aplicação Android para telemóveis e tablets, separada do invólucro Android TV. Usa a interface móvel dos Horários Família, permite utilização em modo vertical e horizontal e preserva as barras do sistema Android. Abre o conteúdo publicado no GitHub Pages sem ativar o modo TV; as alterações à agenda web atualizam-se automaticamente através do mecanismo de versões da aplicação.

A localização é opcional, apenas quando a ferramenta de meteorologia a pede. A aplicação não incorpora a chave da agenda pessoal; se necessário, esta deve ser introduzida no próprio dispositivo, na interface da agenda. Ligações externas abrem no navegador.

A primeira abertura requer ligação à Internet. A app web pode usar o cache do WebView depois de carregada, sujeito ao suporte do dispositivo.

O APK é construído e validado pela workflow `build-android-mobile.yml`. É publicado numa release independente, com assinatura de distribuição direta gerada durante a compilação, não depurável. O código da aplicação web é atualizado sem reinstalação. Para futuras atualizações do invólucro APK, deve conservar-se uma chave de assinatura estável; a assinatura gerada num novo runner pode exigir uma reinstalação em vez de uma atualização por cima.
