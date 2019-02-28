## Resumen de Active Storage

### 1 Qué es Active Storage

Active Storage facilita la carga de archivos a un servicio de almacenamiento en la nube como Amazon S3, Google Cloud Storage o Microsoft Azure Storage y adjunta esos archivos a los objetos de Active Record. Viene con un servicio local basado en disco para desarrollo y pruebas y soporta archivos espejo para servicios subordinados para copias de seguridad y migraciones.

Al usar Active Storage, una aplicación puede transformar las cargas de imágenes con ImageMagick, generar representaciones de imágenes de cargas que no son imágenes, como archivos PDF y videos, y extraer metadatos de archivos arbitrarios.

### 2 Configuración

Active Storage utiliza dos tablas en la base de datos de su aplicación llamadas `active_storage_blobs` y `active_storage_attachments`. Después de crear una nueva aplicación (o actualizar su aplicación a Rails 5.2), ejecute `rails active_storage:install` para generar una migración que cree estas tablas. Use `rails db:migrate` para ejecutar la migración.

Declare servicios de almacenamiento activo en `config/storage.yml`. Para cada servicio que use su aplicación, proporcione un nombre y la configuración requerida. El siguiente ejemplo declara tres servicios denominados `local`, `test` y `amazon`:

```
local:
  service: Disk
  root: <%= Rails.root.join("storage") %>
 
test:
  service: Disk
  root: <%= Rails.root.join("tmp/storage") %>
 
amazon:
  service: S3
  access_key_id: ""
  secret_access_key: ""
```

Indique a Active Storage qué servicio debe usar configurando `Rails.application.config.active_storage.service`. Debido a que es probable que cada entorno utilice un servicio diferente, se recomienda hacerlo en función del entorno. Para usar el servicio de disco del ejemplo anterior en el entorno de desarrollo, debe agregar lo siguiente a `config/environment/development.rb`:

```erb
# Store files locally.
config.active_storage.service = :local
```

To use the Amazon S3 service in production, you add the following to `config/environments/production.rb`:

```
# Store files on Amazon S3.
config.active_storage.service = :amazon
```

Continúe leyendo para obtener más información sobre los adaptadores de servicio integrados (por ejemplo, Disco y S3) y la configuración que requieren.

### 2.1 Disk Service

Declare a Disk service in `config/storage.yml`:

```erb
local:
  service: Disk
  root: <%= Rails.root.join("storage") %>
```

### 2.2 Amazon S3 Service

Declare un servicio S3 en `config/storage.yml`:

```erb
amazon:
  service: S3
  access_key_id: ""
  secret_access_key: ""
  region: ""
  bucket: ""
```

Agregue la gema `aws-sdk-s3` a su `Gemfile`:

```erb
Agregue la gema aws-sdk-s3 a su Gemfile:
```

> Las características principales de Active Storage requieren los siguientes permisos: `s3:ListBucket`, `s3:PutObject`, `s3:GetObject` y `s3:DeleteObject`. Si tiene opciones de carga adicionales configuradas, como la configuración de las ACL, es posible que se requieran permisos adicionales.

> Si desea usar variables de entorno, archivos de configuración SDK estándar, perfiles, perfiles de instancia IAM o roles de tareas, puede omitir las `access_key_id`, `secret_access_key` y `region` del ejemplo anterior. El servicio Amazon S3 admite todas las opciones de autenticación descritas en _AWS SDK documentation_.

### 2.3 Microsoft Azure Storage Service

Declare un servicio Azure Storage en `config/storage.yml`:
```
azure:
  service: AzureStorage
  storage_account_name: ""
  storage_access_key: ""
  container: ""
```

Agregue la gema `azure-storage` al `Gemfile`:
```
gem "azure-storage", require: false
```

### 2.4 Google Cloud Storage Service

Declare  un servicio Google Cloud Storage en `config/storage.yml`:
```
google:
  service: GCS
  credentials: <%= Rails.root.join("path/to/keyfile.json") %>
  project: ""
  bucket: ""
```

Opcionalmente, proporcione un Hash de credenciales en lugar de una ruta de archivo de claves (keyfiles):
```erb
google:
  service: GCS
  credentials:
    type: "service_account"
    project_id: ""
    private_key_id: <%= Rails.application.credentials.dig(:gcs, :private_key_id) %>
    private_key: <%= Rails.application.credentials.dig(:gcs, :private_key).dump %>
    client_email: ""
    client_id: ""
    auth_uri: "https://accounts.google.com/o/oauth2/auth"
    token_uri: "https://accounts.google.com/o/oauth2/token"
    auth_provider_x509_cert_url: "https://www.googleapis.com/oauth2/v1/certs"
    client_x509_cert_url: ""
  project: ""
  bucket: ""
```

Agregue la gema `google-cloud-storage` a su `Gemfile`:
```
gem "google-cloud-storage", "~> 1.8", require: false
```

### 2.5 Mirror Service

Puede mantener múltiples servicios sincronizados definiendo un servicio espejo. Cuando un archivo se carga o elimina, se realiza en todos los servicios duplicados. Los servicios duplicados se pueden utilizar para facilitar una migración entre servicios en producción. Puede iniciar la creación de reflejo en el nuevo servicio, copiar los archivos existentes del servicio antiguo al nuevo, y luego ir todo incluido en el nuevo servicio. Defina cada uno de los servicios que le gustaría usar como se describe anteriormente y haga referencia a ellos desde un servicio duplicado.
```erb
s3_west_coast:
  service: S3
  access_key_id: ""
  secret_access_key: ""
  region: ""
  bucket: ""
 
s3_east_coast:
  service: S3
  access_key_id: ""
  secret_access_key: ""
  region: ""
  bucket: ""
 
production:
  service: Mirror
  primary: s3_east_coast
  mirrors:
    - s3_west_coast
```

> Los archivos se sirven desde el servicio principal.

> Esto no es compatible con la característica de carga directa (direct uploads).

### 3 Attaching Files to Records

** 3.1 has_one_attached **

