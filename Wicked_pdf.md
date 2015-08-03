**1.- Instalación de wkhtmltopdf**

yum install -y xorg-x11-fonts-75dpi
yum install -y xorg-x11-fonts-Type1

wget http://wkhtmltopdf.googlecode.com/files/wkhtmltopdf-0.9.9-static-i386.tar.bz2

tar xvjf wkhtmltopdf-0.9.9-static-i386.tar.bz2

sudo chown root:root wkhtmltopdf-i386

sudo cp wkhtmltopdf-i386 /usr/bin/wkhtmltopdf

**2.-Instalar la gema**

>[Gemfile]

```ruby
gem 'wicked_pdf'
```

>[Consola]
```
$ bundle install
```