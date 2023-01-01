# Raktárkezelő rendszer beadandó - Inventory management system assignment

## Tartalomjegyzék
 - [Bevezető](#Bevezető)
 - [Követelményelemzés](#Követelményelemzés)
 - [Elérhető funkciók](#Elérhető-funkciók)
 - [UML használati esetdiagram](#UML-használati-esetdiagram)
 - [UML osztálydiagram](#UML-osztálydiagram)
 - [ER-model](#ER-model)
 - [Értékelés](#Értékelés)


## Bevezető

A cél egy olyan nyilvántartó rendszer fejlesztése volt, amelyben lehetséges termékeket tárolni a hozzátartozó adataikkal együtt. A raktárba való behozatal alatt itt azt kell érteni, hogy rendelünk termékeket egy külső beszállítótól, majd amikor a termékek megérkeznek akkor rögzítjük ezeket a dolgokat az adatbázisban.

## Követelményelemzés
- Lehetőség a termékek kezeléséhez. Van egy űrlap, ahol lehet hozzáadni új termékeket és az elkészült képet róla pedig feltölteni ezen kívül pedig meglévő termékeket lehet törölni, illetve frissíteni az eltárolt adatait. Egy táblázatban lehessen látni az eltárolt termékeket azok összes adataival
- Lehetőség a kategóriák kezeléséhez. Van egy űrlap, ahol lehet hozzáadni új kategóriákat és ezen létrehozott kategóriák megjelennek egy táblázatban. Lehet törölni a kategóriákat, illetve módosítani a kategóriák nevét.
- Lehetőség a rendelések rögzítéséhez. Itt van egy űrlap, ahol be kell állítani a várható érkezési időt és a rendelt termékeket fel kell sorolni. Ha a várható időn belül megérkezik a rendelés, akkor a teljesített érték igazzá válik a rendszeren belül.
- Egy adott termék tartozhat több kategóriába is pl.: laptop az elektronikai eszközökhöz tartozik és a gaming kategóriába
- A termékek darabszámát lehessen látni, tehát hogy hány termék van éppen raktáron, és termék hozzáadásakor és kivételekor a tranzakciók táblában kerül rögzítésre egy bejegyzés, amiből tudni lehet, hogy valaki módosította egy adott termék darabszámát a raktárban.

## Elérhető funkciók
- Termékek
  - `addProduct(Product p)` - Új termék rögzítése
  - `updateProductById(Integer id, Product p)` - Meglévő termék frissítése
  - `deleteProductById(Integer id)` - Adott termék törlése
  - `getAllProducts()` - Összes termék kilistázása
  - `getProductById(Integer id)` - Adott termék adatainak kiírása
  - `setProductCategory(Integer product_id, Integer category_id)` - Kategória hozzárendelése a termékhez
  - `deleteProductCategory(Integer product_id, Integer category_id)` - Kategória törlése a termékről
  - `uploadPictureToProduct(Integer id, MultipartFile file)` - Kép hozzárendelése a termékhez
- Kategóriák
  - `addNewCategory(Category category)` - Új kategória rögzítése
  - `getCategories()` - Kategóriák kilistázása
  - `getCategoryById(Integer id)` - Adott azonosítójú kategória lekérdezése
  - `deleteCategoryById(Integer id)` - Adott azonosítójú kategória törlése
  - `updateCategoryById(Integer id, Category category)` - Adott azonosítójú kategória frissítése
- Rendelés
  - `createNewOrder(Order o)` - Rendelés rögzítése
  - `getAllOrders()` - Rendelések kilistázása
  - `getOrderById(Integer id)` - Adott azonosítójú rendelés kilistázása
  - `deleteOrderById(Integer id)` - Adott azonosítójú rendelés törlése
  - `addProductToOrder(Integer order_id, Integer product_id, Integer quantity)` - Adott mennyiségű termék hozzárendelése a rendeléshez
  - `deleteProductFromOrder(Integer order_id, Integer product_id)` - Termék eltávolítása a rendelésből
  - `changeOrderStatus(Integer order_id, Boolean status)` - Rendelés státuszának megváltoztatása
- Raktár
  - `addProductToStorage(Integer product_id, Integer quantity)` - Adott mennyiségű termék felvétele a raktárba
  - `removeProductFromStorage(Integer product_id, Integer quantity)` - Adott mennyiségű termék elvétele a raktárból
  - `getProductsFromStorage()` - Terméklista lekérdezése
- Tranzakció
  - `getTransactions()` - Tranzakciók kiíratása
  - `getTransactionById(Integer id)` - Adott azonosítójú tranzakció lekérdezése

## UML használati esetdiagram

![image](https://user-images.githubusercontent.com/28065716/205451294-cae5dda8-3ebc-44ec-b51f-abf9102146f3.png)

## UML osztálydiagram

![image](https://user-images.githubusercontent.com/28065716/205450509-beac11ec-5e13-4f8e-8a28-8c8e4151ffb3.png)

## ER-model
![database_layout](https://user-images.githubusercontent.com/28065716/209709789-52fa088a-8205-400b-a5de-ddba3a4c1e1c.png)


## Értékelés
A Raktárkezelő rendszer program fejlesztése a határidőn belül elkészült. A fejlesztési feladatokat négy részre bontottuk, 1. személy készítette el a backend alkalmazást, 2. személy tesztelte az alkalmazást Postman segítségével, 3. személy készítette el az UML diagramokat és a 4. személy dokumentációt végezte el. A leírt követelmények szerint jártunk el a fejlesztés során. A backend alkalmazást Spring Boot keretrendszer segítségével alkottuk meg. Az API végpontok felsorolva: `products, orders, category, storage`. Az alkalmazás teszteléséhez használtuk a `Postman` nevezetű programot, amely segítéségével API-hívásokat tudtunk kezdeményezni a backend felé. Az API végpontok teszteléséhez használt Postman fájl mellékelve elérhető az alábbi linken: https://pastebin.com/8A2jGZPh. Az alkalmazás fejlesztése során szem előtt tartottuk a REST API követelményeit, a megfelelő HTTP-metódusokat használtuk a program fejlesztése során. 
