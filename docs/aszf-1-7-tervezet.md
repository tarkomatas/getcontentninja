# ÁSZF 1.7: tervezet jogászi átnézésre

Készült: 2026-12-30. **Nem él, nincs közzétéve.** A honlapon az 1.6. verzió áll (hatályos 2027-01-13-tól).

## 1. Új pont a 4.6. után

A száma 4.6.1., így a 4.7–4.12. pontok és a rájuk mutató hivatkozások nem csúsznak el.

### Magyar (irányadó)

> **4.6.1. Fizetőeszköz és sikertelen fizetés.**
>
> a) A Felhasználó az előfizetés teljes ideje alatt köteles érvényes, terhelhető fizetőeszközt fenntartani a
> fiókjában.
>
> b) Ha az előfizetési díj levonása sikertelen, a Szolgáltató a díjat – az első kísérletet is beleszámítva –
> körülbelül két hét alatt összesen négy alkalommal próbálja meg levonni. A sikertelen levonásról a Felhasználót
> e-mailben értesíti.
>
> c) Ha a díj az első sikertelen levonást követő 7 napon belül nem folyik be, a Szolgáltató a Szolgáltatáshoz való
> hozzáférést felfüggesztheti. A felfüggesztés alatt a Felhasználó adatai megmaradnak. Sikeres fizetés után a
> hozzáférés azonnal helyreáll.
>
> d) Ha az utolsó kísérlet is sikertelen, az előfizetés megszűnik. A Szolgáltató ezt követően nem kísérel meg
> további levonást, és a sikertelenül levont díj megfizetését nem követeli.
>
> e) A d) pont szerinti megszűnés után a Felhasználó bármikor újra előfizethet, a megszűnt előfizetésének díján.
>
> f) A bankkártya vagy más fizetőeszköz törlése önmagában nem minősül felmondásnak. Az előfizetés az 5.1. pont
> szerint mondható fel.

### English

> **4.6.1. Payment method and failed payments.**
>
> a) The User must maintain a valid, chargeable payment method in their account throughout the subscription.
>
> b) If a subscription fee cannot be collected, the Provider will attempt to collect it a total of four times over
> approximately two weeks, including the first attempt. The Provider notifies the User of a failed payment by e-mail.
>
> c) If the fee is not received within 7 days of the first failed attempt, the Provider may suspend access to the
> Service. The User's data is retained during the suspension. Access is restored immediately after successful payment.
>
> d) If the last attempt also fails, the subscription ends. The Provider will then make no further attempts to collect
> the fee and will not claim payment of the uncollected fee.
>
> e) After the subscription has ended under point d), the User may subscribe again at any time, at the fee of the
> subscription that ended.
>
> f) Deleting a bank card or other payment method does not in itself constitute cancellation. The subscription can be
> cancelled in accordance with Section 5.1.

## 2. Kérdések a jogásznak

1. **Meddig él a korábbi ár?** Az e) pont nem szab határidőt. A 4.12. pont szerint a díj 30 napos értesítéssel
   módosítható. Kell-e ide utalás arra, hogy ez a megszűnt előfizetés árára is vonatkozik?
2. **Csak a nem fizetés miatti megszűnésre igaz a korábbi ár.** Aki maga mond le, az a rendszerben a mindenkori
   listaáron fizethet elő újra. Az e) pont ezért a d) pontra szűkít. Az 5. pontba kerüljön-e ennek a párja?
3. **Viszony a 10.3. ponthoz.** Az nem fizetésnél „ésszerű" póthatáridőt ír, illetve súlyos esetben azonnali
   megszüntetést enged. Kell-e kimondani, hogy sikertelen levonásnál a 4.6.1. az irányadó?
4. **Meddig maradnak meg az adatok a megszűnés után?** A c) pont csak a felfüggesztés idejére ígér megőrzést. A
   megszűnés-levél szerint az adatok utána is megmaradnak, a melléklet 12. pontja viszont a jogviszony megszűnésekor
   30 napon belüli törlést vagy visszaadást ír elő.
5. **Melléklet 5. pont (személyes adatok típusai).** Ma a feltöltött médiafájlokon szereplő *képmást* nevesíti, a
   *hangot* nem. Javasolt szöveg: „a feltöltött médiafájlokon szereplő képmás, hang és az elhangzottak". Angolul:
   "likenesses and voices appearing in uploaded media files, and what is said in them".
6. **Melléklet 9. pont (30 napos értesítés).** Érdemes kimondani, hogy a „változás" csak az új vagy lecserélt
   adatfeldolgozót jelenti-e, vagy a meglévő új tevékenységét és új adatkörét is.

## 3. Közzététel előtt

- Az app új fizetési szabályai (`fix-suspended-no-new-charge`) és a Stripe 3/5/5 napos beállítása éljen, mire az 1.7.
  hatályba lép. Addig a b), d) és e) pont nem a valós működést írja le.
- 15 napos előzetes e-mail a Felhasználóknak (12.2. pont).
- Élő oldal (HU + EN), új archív fájlok (`v1-7.astro`), link a „Korábbi verziók" sorba, és az app verziólistája
  (`TERMS_VERSIONS`).
