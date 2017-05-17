############## LARAVEL YENİ PROJE BAŞLANGIC KOMUTLARI VE AYARLARI ########################

1- Composer Kurulacak
	
	Windows İçin

	https://getcomposer.org/download/

	Linux İçin

	php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
	php -r "if (hash_file('SHA384', 'composer-setup.php') === '669656bab3166a7aff8a7506b8cb2d1c292f042046c5a994c43155c0be6190fa0355160742ab2e1c88d40d5be660b410') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
	php composer-setup.php
	php -r "unlink('composer-setup.php');"


2- Laravel Kurulacak komut satırında yazılacak kod

	composer global require "laravel/installer"

3- Yeni Proje Oluştur

	composer create-project laravel/laravel proje_adi

4- Laravele Paket Ekleme html ve form paketi xampp/htdocs/yeniproje/ içine girip 
	
	composer require laravelcollective/html

	config/app.php ye eklenecek kod providers içine

 	Collective\Html\HtmlServiceProvider::class,

	config/app.php ye eklenecek kod aliases içine

	'Form' => Collective\Html\FormFacade::class,
	'Html' => Collective\Html\HtmlFacade::class,


5- mysql ile yeni veritabanı uluştur  mysql/bin/ içine girip çalıştırılacak komut
	
	cd mysql/bin/
	mysql -u root -h localhost -p
	create database database_adi;
	
	İsteğe Bağlı Komutlar
	use database_adi;
	show tables;
	show databases;
	create database database_adi;
	drop database database_adi;
	
	

6- Tablo Oluşturma
	
	php artisan make:migration create_tablo-ismi_table

7- Migration Oluşturma oluşturma /database/migrations/tablo-ismi.php de 
   gerekli sql komutlarını yapıp sütünları oluştur sonra aşağıdaki komutu çalıştır https://www.youtube.com/watch?v=yxBJgeuMOjQ
	
	php artisan migrate

8- Model Oluştur /app/ içinde Tablo-ismi.php

	php artisan make:model Tablo-ismi 

9- routes.php de en üste yapılan migrationların kullanılması için alttaki kodu ekle herbiri için ayrı

	use App\Tablo-ismi;

10- git kullanımı

	git init
	git add .
	git commit -m "first commit"
	git remote add repoAdi https://github.com/OgzAkcy/kpts.git
	git push -f repoAdi master

	git clone  https://github.com/OgzAkcy/kpts.git


11- migratede sorun çıkarsa yapılacak işlem app/providers/appservicesproviders.php deki değişiklikler

        use Illuminate\Support\Facades\Schema;
        Schema::defaultStringLength(191);

12- Veritabanı uygulama örnekleri yardımcı kodlar Önce 

        php artisan make:migration create_users_table

* şeklinde çoğul olarak yazıyoruz sonra dosyaya gerekli bilgileri girdikten sonra alttaki komutları çalıştırıyoruz.

        php artisan migrate

* İlgili veritabanı tablosu oluşunca aşağıdaki kodu yazıyoruz.

        php artisan make:model user

* model tekil migrate edilen veritabanı tablo ismi çoğul olacak model dosyasına

        class User extends Model {
	
	protected $table = 'Users';
	protected $fillable =['ad','email'];

	}

* eklenecek route dosyasının üstüne https://www.youtube.com/watch?v=yxBJgeuMOjQ

        use App\User; şeklinde yolunu belirt

* burayı izle


13- Laravel paketleri

	Barrywdh/laravel/Debugbar 	// https://github.com/barryvdh/laravel-debugbar 
		
		composer require barryvdh/laravel-debugbar					// Kurulum komutu
	
		Barryvdh\Debugbar\ServiceProvider::class,					// Providers' e eklenecek
		'Debugbar' => Barryvdh\Debugbar\Facade::class,					// Facade' e eklenecek	
		
		php artisan vendor:publish --provider="Barryvdh\Debugbar\ServiceProvider"    	// Publish Komutu

 	Barryvdh/laravel-ide-helper	// https://github.com/barryvdh/laravel-ide-helper

		composer require barryvdh/laravel-ide-helper					// Kurulum komutu

		Barryvdh\LaravelIdeHelper\IdeHelperServiceProvider::class,			// Providers' e eklenecek

 

	laravelcollective/html		// https://laravelcollective.com/docs/5.4/html

		composer require laravelcollective/html						// Kurulum komutu
		
		Collective\Html\HtmlServiceProvider::class,					// Providers' e eklenecek

      		'Form' => Collective\Html\FormFacade::class,					// Aliases' e eklenecek	
      		'Html' => Collective\Html\HtmlFacade::class,					// Aliases' e eklenecek	

	laracast generator

		composer require laracasts/generators						// Kurulum komutu

		'Laracasts\Generators\GeneratorsServiceProvider'				// Providers' e eklenecek


	doctrine/dbal			// https://packagist.org/packages/doctrine/dbal

		composer require doctrine/dbal							// Kurulum komutu

	intervention/image		// https://packagist.org/packages/intervention/image


		composer require intervention/image						// Kurulum komutu 

		Intervention\Image\ImageServiceProvider::class					// Providers' e eklenecek
		'Image' => Intervention\Image\Facades\Image::class				// Aliases' e eklenecek	



