# Adonet-login
Adonet Login &amp; Mdi Form

Görsel Programlama dersi ödevi için Adonet ve Mdi Form ile bir proje yaptım. Repository design pattern kullanarak yaptığım bu projede;
* 3 parçadan oluşan katmanlı bir mimari yapı kullandım (BusinnesLayer, DataLayer, UI).
* Veritabanı olarak MSSQL kullandım.
### BusinessLayer 
* BusinessLayer katmanının altına Repository isimli bir klasör ve bu klasörün altına Abstract ve Concrete klasörlerini ekledim.
* * Abstract klasörünün içine IBaseRepository isimli bir interface oluşturdum.
* * Concrete klasörünün içine ProductConcreteObject ve UserConcreteObject isimli iki class oluşturdum. 
* BusinnesLayer'ın altına son olarak DataBusinnes class'ını oluşturdum.
### DataLayer
* DataLayer katmanına Product ve User adında iki class oluşturdum.
### UI
* UI katmanına Forms adında bir klasör açtım. 
* Bu klasörün içerisine MDIForm , ProductForm , UserForm, isminde 3 tane form class'ı oluşturdum.
* MDIForm formunun properties kısmından IsMdiContainer sütununu true'ya getirdim.
