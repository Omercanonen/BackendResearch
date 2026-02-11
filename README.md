## Git Nedir?
Git bir versiyon kontrol sistemidir. Projelerde geriye dönük işlemler yapmayı sağlayan, yapılan değişiklikleri kaydeden bir sistemdir.
Bir proje üzerinde bir kişi değil uyumlu şekilde bir ekiple çalışmaya olanak tanır.

## Github Nedir?
Git versiyon kontrol sistemini kullanabilmemizi ve diğer kullanıcılar ile projelerimizi paylaşabildiğimiz bir platformdur.
Public ve private olmak üzere iki tip repo paylaşmamıza olanak tanır. Public repo'lar herkesin erişebildiği üzerinde geliştirme yapabildiği repo tipidir. Private repolar sadece bizim ve bizim paylaştığımız kişilerin erişebildiği repo tipidir.

Git ve Github yazılım projelerinde önemli bir araçtır çünkü:
- Localde çalışan kodda geriye dönüşü olmayan bir hata olsa bile github'da bulunan proje reposundan düzgün ve çalışan kodu geri çekebiliriz.
- Yazılım ekibiyle birlikte herhangi bir çakışma, sorun vs yaşamadan aynı projede kolayca çalışmaya olanak tanır.,
- Public repolar sayesinde diğer kullanıcıların paylaştığı açık kaynaklı projelerden yararlanabilir veya o projelere katkı sağlanabilir.
#### Temel Git Komutları:
-  **init:** İçerisinde olduğun klasörü repo'ya çevirmeyi sağlar.
	`git init`
-  **clone:** Github üzerindeki repoyu locale kopyalar.
	`git clone https://github.com/Omercanonen/kepserver.git`
-  **add:** Dosyaları repoya eklemeyi sağlar
	 `git add . // . ile bütün dosyalar eklenir`
- **commit:** add ile eklenen dosyayı localde bulunan repoya kaydeder.
	`git commit -m "add kepserver simulation project files"`
- **push:** commit ile repoya kaydedilen dosyayı git üzerindeki repoya aktarır.
	`git push -u origin main`
- **pull:** git üzerindeki en güncel proje dosyalarını çeker.
	`git pull origin main` 
- **branch:** Ana kodu bozmadan yeni eklenti, özellik denemek için oluşturulan dalları listeler
	`git branch yeni-dal  //-m ile branchı taşıyıp yeniden adlandırabiliriz.`
- **checkout:** Yeni bir dal oluşturur. (yeni-dal içerisinden gecilen-dal içerisine geçmeyi sağlar.)
	`git checkout gecilen-dal` 
- **merge:** Başka bir dalda yapılan değişiklikleri mevcut dalınla birleştirir
	`git merge yeni-dal /*gecilen-dal içerisinde iken bu komut ile gecilen-dal ve yeni-dal branchlerini birleştiririz.*/`

### Merge Conflict:
İki ayrı branch'te aynı dizide değişiklik yapılırsa veya bir branchte o dizi silinip diğerinde başka bir değişiklik yapıldığında oluşan çakışmaya denir.

**Merge başlarken alınan hata çıktısı:**
```
error: Entry '<fileName>' not uptodate. Cannot merge. (Changes in working directory)
```

**Merge aşamasında alınan hata çıktısı:**
```
error: Entry '<fileName>' would be overwritten by merge. Cannot merge. (Changes in staging area)
```

#### Merge conflict olan kısmı nasıl tespit ederiz?
`git status`  Komutu ile durum tespit edilir.
```
$ git status
On branch main
You have unmerged paths.
(fix conflicts and run "git commit")
(use "git merge --abort" to abort the merge)

Unmerged paths:
(use "git add <file>..." to mark resolution)

both modified:   merge.txt
```
merge.txt dosyasında değişiklik olduğunu ve çakıştığını bu çıktı ile anlıyoruz.

#### Merge Conflict Hatası Çözümü:
- En kolay çözüm dosyalarda çakışan kısmı uyumlu olacak şekilde düzeltmek.
**Git komutları ile çözüm:**
`git status // Merge conflict oluşan dosyaları tespit ederiz`
`git log --merge // --merge ile çakışan alanları listeleyen bir log çıktısı alırız.`
`git diff // dosyalar arasındaki farklılıkları görmek için kullanırız.`

**Merge'a başlarken hata çıktısı alınırsa:**
`git checkout  // Dosya değiştirmek için kullanılır.`
`git reset --mixed // Yapılan değişiklikleri geri almak için kullanılır`

**Merge aşamasında hata çıktısı alınırsa:**
`git merge --abort // merge işlemi başlamadan önceki branch'e döner.`
`git reset // Çakışan dosyaları önceki en iyi durumuna döndürmek için kullanılır.`

## CI/CD Nedir?
Yapılan kod değişikliklerinin ürüne entegre edilmesi ve test edilerek son kullanıcıya ulaştırma süreci.

### Github Actions ile CI/CD Süreci:
- Github üzerinde repo içerisinden actions kısmını açarız
- Actions kısmında bir workflow oluştururuz.

`name: Kepserver Build and Publish`
`on:`
  `workflow_dispatch: # Manuel tetikleme için`
  `push:`
    `branches:`
      `- main
`jobs:`
  `build-and-publish:`
    `runs-on: ubuntu-latest`

    `steps:`
      `- name: Checkout code`
        `uses: actions/checkout@v4`

      `- name: Setup .NET`
        `uses: actions/setup-dotnet@v4`
        `with:`
          `dotnet-version: '9.0'`

      `- name: Restore dependencies`
        `run: dotnet restore`

      `- name: Build`
        `run: dotnet build --configuration Release --no-restore`

      `- name: Publish`
        `run: dotnet publish --configuration Release --no-build --output ./publish_output`
        
- Bu workflow çalıştığında:
	- Kodları ubuntu'ya gönderir.
	- .NET SDK kurar
	- Gerekli paketleri indirir ve hata kontrolü yapar
	- Dosyaları publish eder.

### Azure DevOps ile CI/CD Süreci:
- App Services alanından yeni bir servis oluştururuz.
- Oluşturduğumuz bu servis içinden publish profile indiririz
- Github reposunu açar settings -> Secrets and variables -> Actions kısmına gireriz.
- New repository secret kısmından yeni bir anahtar oluştururuz.
- Workflow dosyasında bu anahtar ile deploy kısmını ekleriz.

------------------------------
## Software Development Life Cycle (SDLC)
### Agile
Yazılım projesini parçalara bölerek takım halinde çalışıp projeyi küçük parçalar halinde hızlıca kullanıma sunmayı hedefler.
Planlama -> Analiz -> Tasarlama -> Uygulama -> Test -> Kullanıma Sunma
Agile metodları bu döngüye dayanır.
- **Planlama:** Proje hedeflerinin belirlendiği, iş adımlarının oluşturulduğu aşama
- **Analiz:** Belirlenen iş adımlarının detaylandırıldığı, ihtiyaçların belirlendiği ve teknik altyapının            netleştiği aşama
- **Tasarlama:** Yazılım mimarisinin, kullanıcı arayüzünün, veri yapısının belirlendiği aşama
- **Uygulama:** Belirlenen mimarinin, arayüzün, veri yapısının yazıldığı ve hayata geçirildiği aşama
- **Test:** Yazılan kodların test edildiği aşama
- **Kullanıma Sunma:** Yazılan ve test edilen ürünün son kullanıcıya sunulduğu aşama

#### Scrum:
Projeyi sprintlere bölerek her sprint sonunda çıkacak olan ürünün bir parçası çalışır halde çıkması hedeflenir.
- Her sprint genellikle 2-4 hafta olur.
- Günlük toplantılar ile o gün yapılacak işler belirlenir ve yapılır.
#### Kanban:
Kanban tahtası süreci görselleştirmeye odaklanır. To Do, In Progress, Test, Done kartları haline yapılacak işleri, ve o işlerin hangi aşamada olduğunu görselleştirmeyi sağlar. 
Trello kanban tahtasına örnek verilebilir.
- **To Do:** Yapılacak işleri belirten alan
- **In Progress:** Üzerinde çalışılan işleri belirten alan
- **Test:** Geliştirilmesi bitmiş, test edilecek işleri belirten alan
- **Done:** Geliştirilmesi ve test aşaması bitmiş, tamamlanmış işleri belirten alan.
------------------------------------------------

## .NET Nedir?
.NET Microsoft tarafından geliştirilen bir yazılım platformudur.. Web, IoT, mobil, vs. gibi platformlarda uygulama geliştirmeyi sağlayan açık kaynaklı bir platformdur.
- Visual Studio, Visual Studio Code, vs. gibi birçok IDE ile kullanılabilir.
- Farklı sistemlerin api ile birbiriyle haberleşmesini sağlar
- C#, F#, VisualBasic gibi dilleri destekler

**.NET Framework:** .NET'in ilk sürümü 2002'de yayınlandı. Sadece windows platformlarda çalışır. 
**.NET Core:** .NET Framework'ten sonra geliştirilmiştir. .NET Frameworkten farklı olarak açık kaynaklı ve linux macOS gibi platformları destekler.
**.NET 7/8+:** En güncel .NET sürümleridir, framework ve core gibi ayrımları tek bir çatı altında birleştirir. 

| .NET Framework       | .NET Core               | .NET 7/8+                           |
| -------------------- | ----------------------- | ----------------------------------- |
| Windows              | Windows, Linux, MacOS   | Windows, Linux, MacOS, Android, IOS |
| Kapalı Kaynak        | Açık Kaynak             | Açık Kaynak                         |
| Monolitik Mimari     | Modüler Mimari          | Modüler ve Birleştirilmiş Mimari    |
| Windows Uygulamaları | Cloud, Web Uygulamaları | Web, Mobil, IoT, vs. Uygulamaları   |
| Visual Studio        | VS, VS Code             | VS, VS Code, Rider, JetBrains       |

`PM> dotnet --info`

`.NET SDK:`

 `Version:           9.0.305 //.NET SDK versiyonu` 
 
 `Commit:            3fc74f3529 // Commit hash'i`
 
 `Workload version:  9.0.300-manifests.6fcb754b //Android, ios platform versiyonları`
 
 `MSBuild version:   17.14.21+8929ca9e3 // projeleri derleyen sistem sürümü .csproj`
 

`Runtime Environment:`
 `OS Name:     Windows //Kurulu olduğu platform ismi`
 `OS Version:  10.0.22631 //Platform versiyonu`
 `OS Platform: Windows //Platform tipi`
 `RID:         win-x64`
 `Base Path:   C:\Program Files\dotnet\sdk\9.0.305\`

`.NET workloads installed:`
`There are no installed workloads to display.`
`Configured to use loose manifests when installing new manifests.`

`Host:`
  `Version:      9.0.9`
  `Architecture: x64`
  `Commit:       893c2ebbd4`

`.NET SDKs installed:`
  `9.0.305 [C:\Program Files\dotnet\sdk] //Sadece .NET 9 SDK kurulu olduğunu belirtir`
  
### Senkron ve Asenkron Programlama:

**Senkron Programlama:** 
Kodlar senkron çalışır, bir işlem bitmeden diğer işleme başlanmaz, doğrusal bir yapı mevcuttur.
Örneğin bir thread bir istek gönderdiğinde cpu o thread'i beklemeye alır, o işlem bitene kadar başka hiçbir thread çalışmaz

**Asenkron Programlama:**
Bir işlem yapılırken, arkada başka bir işlem çalışabilir.
Örneğin bir thread istek başlattığında başka bir işlem yapmak üzere işlem havuzuna geri döner, başka bir istek gelirse o isteği yerine getirir. İstek hazır olduğunda bir kesme sinyali gelir ve thread o işleme geri döner.

- **Task:** Bir işi temsil eden nesne.
- **ASync, :** Tanımlandığı fonksiyonu asenkron yapmak için kullanılır.
- **Await:** Tanımlandığı bir işi asenkron yapmak için kullanılır. İşlem sırasında thread'i serbest bırakarak başka iş yapmasına olanak tanır.
- **ConfigureAwait:** Await tanımından farklı olarak tanımlandığı işi bitirdikten sonra orijinal context'e dönülüp dönülmeyeceğini belirler.
	ConfigureAwait(true); // await ile aynı işi yapar orhinal thread'e dönmesini sağlar.
	ConfigureAwait(false); // thread'e context'e dönme mesajı verir
`public async Task<IActionResult> StockCreate()`
Örnek olarak yukarıdaki kod stok oluşturmak için tanımlanan asenkron bir fonksiyondur.
async tanımlanmayan bir fonksiyonda await kullanılamaz.

**Arrow Function(=>):** Lambda fonksiyonu tanımlamak için kullanılır.
`if (!dbContext.Stocks.Any(e => e.StockId == StockId))`
Yukarıda verilen örnek kodda  Stocks tablosunda herhangi bir kayıt var mı diye kontrol eder. 
=> ifadesinin solunda bulunan e nesneyi ifade eder, sağında bulunan e.StockId == StockId ifadesi yapılacak işlemi ifade eder.
Eğer e stocks tablosunda herhangi bir stockid ile eşleşirse if bloğunun içerisine girer ve içerisindeki işlemi yapar.

## BackEnd

**Backend Nedir?**
Yazılım uygulamasında kullanıcının görmediği, belirli bir iş mantığının çalıştığı, veri tabanı işlemleri yapılan, güvenliğin sağlandığı alan.

**Frontend Nedir?**
Yazılım uygulamasında kullanıcıyla etkileşime geçen, görsel olarak göze hitap eden, backend tarafında çalışan iş mantığının kullanıcıya sunulduğu alan.

**Web Sunucusu Nedir?**
Oluşturulan web uygulamasını içerisinde barındıran, kullanıcıların isteklerini karşılayan ve cevap döndüren yapılardır.

**API Nedir?**
API (Application Programming Interface) belirli kurallar, protokoller çerçevesinde  yazılım projeleri arasındaki iletişimi sağlayan araçtır.
- **WEB API:** HTTP protokolünü kullanarak internet üzerinden veri iletişimini sağlayan api.
- **DATA API:** Veri tabanı yönetim sistemleri ve uygulamaların iletişimini sağlayan api.
- **Operating Systems APIs:** Uygulamaların işletim sistemi servislerini ve kaynaklarını nasıl kullandığını izlemek için kullanılan api.
- **Remote APIs:** Uygulamaların farklı cihazlarla bağlantısını sağlamak için kullanılan api.

**HTTP Nedir?** 
Tarayıcı ile sunucu arasındaki iletişimi kuran protokol
- **GET:** Sunucudan veri okur
- **POST:** Sunucuya veri ekler
- **PUT:** Sunucuda var olan veriyi günceller
- **DELETE:** Sunucuda olan veriyi siler

**RESTful Servisler:**
Web servisleri belirli bir standartta tasarlamak için kullanılan mimari. RESTFul Servislerin çalışma mantığı şu şekildedir:
1. Client istek gönderir
2. Web sunucu isteği karşılar
3. REST API gelen isteği iletir
4. Servis mantığında istek işlenir
5. Veritabanına erişilir
6. Cevap gönderilir

**JSON:**
İki sistem arasında veri taşımak için kullanılan hafif ve hızlı text dosyalarıdır.
```
{ "name" : "John Smith",
"sku" : "20223", 
"price" : 23.95,
"shipTo" : { "name" : "Jane Smith", 
		  "address" : "123 Maple Street", 
		  "city" : "Pretendville", 
		  "state" : "NY", 
		  "zip" : "12345" },
 "billTo" : { "name" : "John Smith",
		 "address" : "123 Maple Street",
		  "city" : "Pretendville",
		  "state" : "NY", "zip" : "12345" }
}
```


**SOAP:**
XML tabanlı bir web servis protokolüdür.
```
<Envelope>
   <Body>
      <GetStock>
         <Id>5</Id>
      </GetStock>
   </Body>
</Envelope>
```
JSON'a göre daha karmaşık.
Bankacılık, kurumsal ERP sistemleri gibi sistemlerde kullanılır.

**GRAPHQL:**
Api sorgulama dilidir. JSON formatında sorgulama yapar.
```
{
  user(id: 5) {
    name
    email
  }
}
```
Örnek mesajda görüldüğü gibi id:5 olan user'ın sadece name ve email bilgilerine istekte bulunur ve bunları çeker.

-------------------------
## ASP.NET

**ASP.NET ve ASP.NET CORE Farkı:**
.NET platformundan farklı olarak ASP.NET web uygulamaları geliştirmek için kullanılan platformdur. 
ASP.NET CORE MacOS, Linux, Windows gibi işletim sistemlerinde kullanılmak için geliştirilmiş ASP.NET sürümüdür.

**MVC Nedir?**
Uygulamanın katmanlı ve düzenli bir mimaride geliştirilmesini sağlayan bir yapıdır. Model View Controller yapısında class'lar model içerisine, frontend tasarımları view içerisine, fonksiyonlar ve iş mantığı controller içerisine yazılır.
View-> Controller -> Model
- View kullanıcının eriştiği, isteklerde bulunduğu arayüz
- Controller View ile Model arasındaki ilişkiyi belirli iş mantığına göre kuran aracı
- Model nesnelerin bulunduğu veri yapısının ve kuralların tanımlandığı katman

**Middleware nedir?**
ASP.NET Core'da gelen HTTP isteğini karşılayan ve işleyen ara bileşendir.
Program.cs dosyası içerisine yazılır. Örnek middleware yapısı şu şekilde olabilir:
```
var app = builder.Build();

app.UseHttpsRedirection();
app.UseStaticFiles();

app.UseRouting();

app.UseAuthentication();
app.UseAuthorization();
```

**Worker, Background Job Nedir?**
Worker belirli görevleri arka planda otomatik şekilde gerçekleştiren .net yapısıdır.
Herhangi bir zaman dilimine tanımlanıp spesifik bir iş için geliştirilebilir.
Örneğin günün belirli saatlerinde web servisinden gelen kayıtları otomatik olarak db'ye kayıt edebilir.

**Dependency Injection (DI) nedir?**
Bir sınıfın ihtiyaç duyduğu bağımlılıkları dışarıdan almasıdır. Program.cs içerisine yazılır.
```
builder.Services.AddScoped<InvoiceService>();
builder.Services.AddScoped<StockService>();
```
Örneğin bu projede program.cs içerisinde bulunan bu satırlarda, InvoiceService ve StockService servisleri kaydedilir. İhtiyaç duyulan sınıflarda bu servisler otomatik olarak enjekte edilir.

----------------------------
## Veri Tabanı ve ORM
**SQL Nedir?**
İlişkisel veritabanları ile işlem yapmak için kullanılan sorgu dili

**İlişkisel Veri tabanı:**
Veritabanı içerisindeki tabloların birbirine bağımlı olduğu, aralarında belirli ilişkilerin bulunduğu yapı. MSSQL, MYSQL, PostgreSQL örnek olarak verilebilir

**İlişkisel olmayan Veri tabanı:**
Veritabanı içerisinde tablo bulunmayan ilişkisel veri tabanı kurallarına bağlı olmayan genellikle birbirinden bağımsız olan yapı. MongoDB, Redis örnek olarak verilebilir.

**ORM**
OOP dilleri ile ilişkisel veritabanları arasındaki ilişkiyi sağlayan yapıdır.
.NET tarafında sql sorgusu yazmadan orm sayesinde mssql tarafında sorgu ORM'ler sayesinde yapılabilir.

**Entity Framework Core** 
.NET için geliştirilmiş bir ORM kütüphanesidir.
Class -> table eşleşmesini,
LINQ -> SQL sorgularını çevrimini vs. yapar

**DBContext**
.NET Projesindeki class'lar ile SQL içerisindeki tabloları tanımlamayı sağlar 
`public DbSet<Customer> Customer { get; set; }`
Şeklinde kullanılır ve tablolar ile ilgili bazı kuralları yazmamızı sağlar.

**LINQ Sorguları**
.NET tarafında yazılan LinQ sorguları SQL tabanında tablolardan sorgu yapmamızı sağlar.

**Code-First**
Önce kodun yazıldığı classların kod tarafında oluşturulduğu daha sonrasında  migrationlar ile sql tarafında oluşturulduğu yaklaşım.

**Database-First**
Önce veritabanı tarafında tabloların tasarlanıp daha sonrasında .NET tarafında class'ların tasarlanmasını benimseyen yaklaşım.

**SQL Sorguları:**
- **SELECT:** Tablo içerisindeki verileri sorgulamamızı sağlayan komut. 
		`SELECT * FROM Stocks`
- **INSERT:** Tablo içerisine kayıt eklemek için kullanılan komut.
`INSERT INTO Customers (CustomerName, ContactName, Address, City, PostalCode, Country)`  
`VALUES ('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway');`
- **UPDATE:** Tablo içerisindeki kayıtları güncellemek için kullanılan komut.
```
		UPDATE Customer
		SET  Age = 25
		WHERE CustomerName = 'Isabella';
```
- **DELETE:** Tablo içerisindeki kayıtları silmek için kullanılan komut. Eğer silmek istediğin veride FK bağlantısı varsa hata verir. Eğer DELETE ile tablo tamamen silinirse otomatik artan id değeri var ise 0'dan başlamaz silmeden önceki id değerinden bir fazla değer alarak başlar
		`DELETE FROM Customers WHERE CustomerName='Alfreds Futterkiste';`
- **TRUNCATE:** Tablo içerisinde bulunan tüm kayıtları siler. Eğer silmek istediğin tabloda FK bağlantısı varsa hata verir. Truncate ile tablo silinirse tamamen temizlenmiş olur eğer otomatik artan id değeri var ise 0'dan tekrar başlar
		`TRUNCATE TABLE Categories;`
-------------------------------

## Güvenlik ve Performans

**Authentication vs Authorization**
- Authentication kimlik doğrulama yapısıdır. Kullanıcı gerçekten o kişi mi? kontrol eder.
- Authorization yetkilendirme yapısıdır. Kullanıcının sistemde hangi alanlara erişebileceğini yönetir

**JWT (JSON Web Token)**
Taraflar arasındaki veri iletişimini ve bunun doğrulanmasını sağlayan tokendir.
Kullanıcı kimlik bilgilerini ve yetkilerini içinde bulundurur.
Header. Payload. Signature  yapısı mevcuttur.
Header Örneği: 
Token hakkında bilgileri tutar
```
{  
    "alg": "HS256",  
    "typ": "JWT"  
}
```
Payload Örneği:
Taşınacak veriyi tutar.
```
{  
    "userId": 123,  
    "role": "admin",  
    "exp": 1672531199  
}
```
Signature Örneği: 
Tokenin yetkilendirmesi ve güvenliği için gerekli imzayı tutar
```
HMACSHA256(  
    base64UrlEncode(header) + "." + base64UrlEncode(payload),  
    secret  
)

```
**OAuth**
Farklı uygulamalarda yeni bir kimlik oluşturmaya gerek kalmadan oturum açmayı sağlar. Farklı uygulamalara girerken google ile giriş yapabilmemiz buna bir örnektir. Authorization protokolüdür
- Her istekte imza kullanır
- HTTPS zorunlu değildir
- Token+secret mantığını kullanır
- Karmaşık bir yapıdadır

**OAuth 2.0**
OAuth ile aynı yapıyı barındırır ve aynı işlevi yapar.
- İmza mekanizması yoktur
- HTTPS zorunludur
- Token tabanlıdır
- OAuth'a kıyasla daha basittir

**OpenID**
OAuth 2.0 protokolünü Authentication için kullanılmasını sağlamak amacıyla geliştirilmiş bir araçtır.

**OpenIddict**
.NET Core için geliştirilen OAuth 2.0 + OpenID kullanılan kütüphanedir
- JWT üretilebilir
- Login sistemi oluşturulabilir
- Refresh Token üretilebilir

### Performans Arttırımı

#### Redis Cache
- Redis açık kaynaklı bir ram üzerinde çalışan veri deposudur.
- Key-Value veri yapsını kullanır
- Db'ye erişme yönteminden çok daha hızlı çalışır
Çok sık kullanılan, erişim sağlanan verileri db yerine ram üzerine kaydeder ve ram üzerinden çeker
Web uygulamalarından session bilgisini tutmak için kullanılır
IoT verilerini hızlıca aktarmak için kullanılır
- Kullanılan sistemlerde db'ye yük binmesini önler
- Gelen isteklere cevap süresini düşürür
- Büyük veri okuma işlemlerinde ram üzerinden hızlıca cevap verir

#### AsNoTracking
Yapılan bir sorguda döndürülen tüm nesneler izlenir ve bu nesne üzerindeki tüm değişiklikler takip edilir. Eğer gelen bu nesneler üzerinde bir değişiklik yapmayacaksak bu durum sisteme ekstra yük bindirir. AsNoTracking ile bu takip yapısını devre dışı bırakırız ve bu sayede ekstra işlemlerden kaçınırız.

#### IAsyncEnumerable
Veri üzerinde foreach ile sıra sıra gezinmenin dışında asenkron gezinmeyi sağlar.
- Dbden veri çekerken bütün veriyi hemen çekmek yerine parça parça çekerek daha maliyetsiz işlem yaparız
- Büyük bir liste yapısını ram üzerine almak yerine tek tek kullanırız
- IoT verilerini gerçek zamanlı şekilde stream edebiliriz
-------------
### OWASP TOP 10
####  Broken Access Control
 Kullanıcıların yetkileri dışında verilere erişebilmesi.
#### Cryptographic Failures
Veri şifrelemede zayıf algoritmalar veya eksik şifreleme kullanımı.
#### Injection
SQL, NoSQL gibi db'lere komut sızmaları ile saldırganın erişmesi ve manipulasyon yapabilmesi
#### Insecure Design
Güvenlik ihtiyaçlarının tasarım aşamasında göz ardı edildiği sistemler.
#### Security Misconfiguration
Sistemde varsayılan şifreler kullanmak, debug modunu açık bırakmak gibi yanlış ve eksik yapılandırılan sistemler.
#### Vulnerable and Outdated Components
Güvenlik açıkları bulunan veya eski kütüphaneleri kullanmak 
#### Identification and Authentication Failures
Giriş işlemlerinde kimlik doğrulama hataları, zayıf şifre kullanımı veya token yönetim hataları
#### Software and Data Integrity Failures
Kod veya veri bütünlüğünün korunamaması, veri transferleri veya paketlerin doğrulanmadan yapılması, çalıştırılması.
#### Security Logging and Monitoring Failures
Güvenlik olaylarının yeterince loglanmaması ya da bu logların doğru şekilde izlenmemesi.
#### Server-Side Request Forgery (SSRF)
Sunucunun server tarafındaki url'lere iç ağ ve sistemlere yetkisiz erişim yapması

### XSS
Web uygulamalarında zararlı js kodlarının input alanlarına girilmesi ile sisteme sızılması
Bu saldırıdan korunmak için çeşitli araçlar bulunur, bunlardan biri DOMPurify Senitizer aracı,
Bu belgenin ekler kısmına XSS ve DOMPurify Senitizer aracı ile ilgili bir rapor eklenmiştir.

### ASP.NET Core ile alınabilecek önlemler
#### Cookie ayarları
```
builder.Services.ConfigureApplicationCookie(options =>
{
    options.LoginPath = "/Account/Login";
    options.AccessDeniedPath = "/Account/AccessDenied"; 

    options.ExpireTimeSpan = TimeSpan.FromDays(14);
    options.SlidingExpiration = true;
    options.Cookie.HttpOnly = true;
});
```
Cookie kullanarak, HttpOnly ile js erişimini engelleriz böylece xss saldırılarını engelleriz, session hijacking riskini azaltırız.

#### HTTPS ve HSTS
```
app.UseHttpsRedirection();
app.UseHsts();
```
Tüm veri trafiğini şifreleriz, MITM saldırılarını önleriz.

### Girdi Temizleme
Kullanıcıdan gelen veriyi html ve js karakterlerinden temizleyerek XSS riskini azaltabiliriz.
DOMPurify gibi XSS Sanitizer araçları kullanabiliriz.

---------------------------

## Logging ve Hata Yönetimi

### Logging
Logging işlemi yazılımın çalışması sırasında yapılan tüm işlemleri kaydetme işlemidir.
Çalışma sırasında alınan hataları yapılan işlemleri vs. buradan takip ederiz.

- Trace: En detaylı log mesajıdır, varsayılan olarak kapalıdır uygulamaya ait hassas veriler içerir
- Debug: Geliştirme ve debug için kullanılır.
- Information: Genel akışı takip eder
- Warning: Hataları ve uygulamayı durdurmayan bilgileri içerir
- Error: Yakalanmış hataları ve uygulamayı durduran başarısız işlemleri içerir
- Critical: Anlık müdahale gerektiren kritik hataları içerir

### Global exception handling
try-catch blokları yazmak yerine büyük projelerde bu işlem için middleware kullanılabilir.
UseExceptionHandler ile hataları yakalayan bir ara katman ekleriz. 


### UseExceptionHandler ve ILogger
```
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Home/Error");
    app.UseHsts();
}
```
Genel bir UseExceptionHandler kullanım ifadesidir. Program.cs içerisine yazılır, herhangi bir hata olması durumunda Error sayfasına yönlendirir.

ILogger ile alınan loglar log seviyesine göre tutar.
```
private readonly ILogger<HomeController> _logger;

    public HomeController(ILogger<HomeController> logger)
    {
        _logger = logger;
    }
```
Yukarıdaki ifade ile .NET projelerine entegre edilebilir.

-----------------------------
## Yazılım Geliştirme Prensipleri

### SOLID
SOLID prensibi temel olarak 5 prensip içerir:
- **SRP:** Bir sınıf sadece bir işlemden sorumlu olmalı
- **OCP:** Sınıflar değişime açık olmalı
- **LSP:** Alt sınıflar, üstteki sınıfların yerini alabilmeli
- **ISP:** Büyük arayüzleri küçük parçalara ayır
- **DIP:** Sınıflar arası bağımlılık olabildiğince az olmalıdır
```
namespace Deneme.Services
{
    public interface IStockService
    {
        bool ChangeStock(int stockId, int quantityChange);
    }

    public class StockService : IStockService
    {
        private readonly AppDbContext _context;

        public StockService(AppDbContext context)
        {
            _context = context;
        }

        public bool ChangeStock(int stockId, int quantityChange)
        {
            var stock = _context.Stocks.FirstOrDefault(s => s.StockId == stockId);
            if (stock == null || stock.Quantity + quantityChange < 0)
            {
                return false;
            }
            stock.Quantity += quantityChange;
            _context.SaveChanges();
            return true;
        }
    }
}
```
Bu kod örneğinde solid prensiplerine uygun bir yapı bulunmaktadır.

### Design Patterns
#### Repository Pattern:
Db erişim kodunu soyutlamak, iş mantığı ile veri erişimini ayırmak temel amaçtır.

```
// Interface
public interface IStockRepository
{
    Stock GetStockById(int id);
    void AddStock(Stock stock);
    void Save();
}

// Repository
public class StockRepository : IStockRepository
{
    private readonly AppDbContext _context;
    public StockRepository(AppDbContext context)
    {
        _context = context;
    }

    public Stock GetStockById(int id) => _context.Stocks.FirstOrDefault(s => s.StockId == id);

    public void AddStock(Stock stock) => _context.Stocks.Add(stock);

    public void Save() => _context.SaveChanges();
}

```

	Repo içerisinde interface implemente edip context ile veri tabanına erişim sağlıyor.
	Dbcontext'i dışarıdan alıyoruz.

#### Factory Pattern:
Client kodunu değiştirmeden merkezi bir yapı ile nesne oluşturmayı sağlar. 
```
// Abstract product
public interface IInvoice
{
    void Generate();
}

// Concrete products
public class SaleInvoice : IInvoice
{
    public void Generate() => Console.WriteLine("Satış faturası oluşturuldu.");
}

public class PurchaseInvoice : IInvoice
{
    public void Generate() => Console.WriteLine("Alış faturası oluşturuldu.");
}

// Factory
public static class InvoiceFactory
{
    public static IInvoice CreateInvoice(string type)
    {
        return type switch
        {
            "sale" => new SaleInvoice(),
            "purchase" => new PurchaseInvoice(),
            _ => throw new ArgumentException("Geçersiz fatura tipi")
        };
    }
}

```
	IInvoice interface'i ile tüm fatura tiplerini tek bir merkezden kalıtarak yönetiyoruz, bu sayede ana yapıyı her seferinde değiştirmek zorunda kalmıyoruz.
### Clean Code
Yazılan projenin daha düzenli, daha anlaşılır ve ileride yapılacak değişikliklere daha uygun olması amacıyla clean code önemlidir. Yazılan kodun başka birinin anlaması yazılım ekibine yeni biri geldiğinde üzerinde çalışan projeye daha hızlı entegre olabilmesini sağlar. Yeni özellikler eklendiğinde yazılan kod karışmaz ve daha düzenli mimari ortaya çıkar. 

----------------------------
### Mimari Desenleri:
#### Katmanlı Mimari:
Uygulamada yazılacak tüm yapıları, uygulama, iş mantığı, veri erişim, veritabanı gibi katmanlara ayırır. 
- **Sunum Katmanı:** Kullanıcıların etkileşime girdiği katmandır.
- **İş Mantığı Katmanı:** Uygulamanın kurallarının yazıldığı, verinin işlendiği katman.
- **Veri Erişim Katmanı:** Veritabanı işlemlerinin yapıldığı katman.
- **Veritabanı Katmanı:** Verilerin tutulduğu katman.
Prototip ve basit CRUD projelerinde kullanılabilir.

#### Clean Architecture & Hexagonal
Bu mimarilerde merkeze bağımlılık mevcuttur. İş mantığı merkeze alınır, veritabanı, UI, API vs. araçlar dış katmanda bulunur. 
- **Entities:** Uygulamanın temelidir, iş kuralları bu katmanda bulunur.
- **Use Cases:** Uygulamanın ne yapacağını belirler, örneğin sipariş oluştur komutunu verir sadece Entities katmanına bağlıdır.
- **Interface Adapters:** Veriyi alıp Use Case katmanının anlayabileceği formata çevirir (HTTP istekleri).  
- **Frameworks:** Kullanıcı arayüzü, Veritabanı, Frameworkler bu katmanda yer alır.
Karmaşık iş kuralları olan ve uzun ömürlü projelerde kullanılır.

#### Mikroservisler: 
Uygulamayı tek blok yerine küçük ve basit parçalara böler. Bütün parçaların bir işlevi vardır ve birbirinden bağımsızdır. Çok fazla kullanıcıya hitap eden uygulamalarda kullanılır.
