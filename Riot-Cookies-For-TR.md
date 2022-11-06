Eğer ki şifrenizi kullanarak giriş yapmak istemiyorsanız, Google/Facebook/Apple hesap şifreleri de dahil, ya da basitçe risk almak istemiyorsanız, çerezlerinizle de giriş yapabilirsiniz, botun mağazayı gösterebilmesi için yapmanız gereken tek şey bu.

Dediğimiz gibi, çerezleriniz şifre olarak oyun için ve website için de kullanılabilir. Ancak bazı yönergeleri atladığı için çerezler, daha az güvenilirlerdir.  [2FA](https://www.riotgames.com/en/news/multi-factor-authentication-has-arrived).

Genellemek gerekirse, çerezleri kullanırken dikkatli olun.

## Riot çerezlerini nasıl elde edersiniz?

Bu rehber Google Chrome içindir, ancak DEVTOOLS'u olan herhangi bir tarayıcıda da çalışabilir. (Firefox hariç, çünkü çerezler çok uzunsa göstermeyebilir.)

İlk olarak, [account.riotgames.com](https://account.riotgames.com/) adresine gidin ve giriş yaptığınızdan emin olun.

Sonra:

1. Yeni bir sekme açıp DEVTOOLS'u açmak için `F12` tuşuna (ya da `Ctrl+Shift+I` /`⌥⌘I` ) basın ve sağ üstteki `Ağ` kısmına gidin.
2. Ağ penceresinin açılmasıyla o sekmede şu bağlantıyı açın. `https://auth.riotgames.com/`
3. Ağ penceresinde `auth.riotgames.com` isimli yeni bir ağ yönlendirme isteği görünmelidir, ona tıklayın.

<img src="https://user-images.githubusercontent.com/117569303/200164649-abc81818-e736-4b26-819e-1962c61a76e0.png" alt="valorant demo" width="700"/>

<br></br>

4. Açılan yeni pencerede, `Request Headers` paragrafını görene kadar en aşağıya kaydırın ve `cookie` yazısını görmeye çalışın.

<img src="https://user-images.githubusercontent.com/117569303/200164630-ced234c7-3221-42f3-8509-0c4725e7ab41.png" alt="valorant demo" width="1000"/>

<br></br>

Bunlar sizin çerezlerinizdir, onları `/cookies` komutuyla kullanabilirsiniz.