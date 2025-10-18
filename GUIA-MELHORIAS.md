# 🚀 Guia de Melhorias - php-di-exemplo

## 📖 Sobre este Guia

Este documento fornece um **roteiro passo a passo** para melhorar o projeto, transformando-o de um exemplo educacional em uma aplicação pronta para produção.

---

## 🎯 Objetivo

Evoluir o projeto de:
- **Estado Atual:** Exemplo didático funcional (51.7% production-ready)
- **Estado Desejado:** Aplicação robusta para produção (>85% production-ready)

---

## 📋 FASE 1: CORREÇÕES CRÍTICAS

**Tempo Estimado:** 1 dia
**Complexidade:** Baixa
**Impacto:** Alto

### 1.1 Corrigir Bugs de Exception

**Problema:**
```php
// ❌ ERRADO - Código atual
throw Exception('Campo ds_nome não informado');
```

**Solução:**
```php
// ✅ CORRETO
throw new Exception('Campo ds_nome não informado');
```

**Arquivos a Modificar:**
1. `src/Domain/Repository/UsuarioMemoryRepository.php` - Linhas 64, 68
2. `src/Domain/Repository/UsuarioSQLiteRepository.php` - Linha 80

**Comandos:**
```bash
# Buscar todas as ocorrências
grep -rn "throw Exception" src/

# Após correção, testar
php vendor/bin/phpunit --bootstrap ./test/bootstrap.php ./test
```

---

### 1.2 Remover Código Comentado

**Arquivos a Limpar:**
```php
// src/Service/UsuarioService.php
// Remover linhas 51, 67, 78: // var_dump($this->listarUsuarios());

// src/Action/Action.php
// Remover linha 39: // $this->logger = $logger;
```

**Verificar:**
```bash
# Encontrar código comentado
grep -rn "// var_dump" src/
grep -rn "// \$" src/
```

---

### 1.3 Habilitar Sistema de Logging

**Passo 1:** Instalar dependência de logging
```bash
php composer.phar require monolog/monolog
```

**Passo 2:** Criar configuração de logger em `src/Config/logging.php`
```php
<?php
declare(strict_types=1);

use Monolog\Logger;
use Monolog\Handler\StreamHandler;
use Monolog\Handler\RotatingFileHandler;
use Psr\Log\LoggerInterface;

return function (DI\ContainerBuilder $containerBuilder) {
    $containerBuilder->addDefinitions([
        LoggerInterface::class => function() {
            $logger = new Logger('app');

            // Log para arquivo
            $logger->pushHandler(
                new RotatingFileHandler(__DIR__ . '/../../logs/app.log', 14, Logger::DEBUG)
            );

            // Log para console em desenvolvimento
            if (getenv('APP_ENV') !== 'production') {
                $logger->pushHandler(
                    new StreamHandler('php://stdout', Logger::DEBUG)
                );
            }

            return $logger;
        }
    ]);
};
```

**Passo 3:** Carregar configuração em `public/index.php`
```php
// Adicionar após linha 22
$fnlogging = require __DIR__ . '/../src/Config/logging.php';
$fnlogging($containerBuilder);
```

**Passo 4:** Habilitar logger em `src/Action/Action.php`
```php
// Linha 37-40, descomentar e ajustar:
public function __construct(LoggerInterface $logger)
{
    $this->logger = $logger;
}
```

**Passo 5:** Criar diretório de logs
```bash
mkdir logs
echo "logs/" >> .gitignore
```

---

## 📋 FASE 2: SEGURANÇA BÁSICA

**Tempo Estimado:** 2-3 dias
**Complexidade:** Média
**Impacto:** Crítico

### 2.1 Implementar Autenticação JWT

**Passo 1:** Instalar dependências
```bash
php composer.phar require firebase/php-jwt
```

**Passo 2:** Criar serviço de autenticação
```php
// src/Service/AuthService.php
<?php
declare(strict_types=1);

namespace App\Service;

use Firebase\JWT\JWT;
use Firebase\JWT\Key;

class AuthService
{
    private string $secretKey;
    private string $algorithm = 'HS256';

    public function __construct()
    {
        $this->secretKey = getenv('JWT_SECRET') ?: 'your-secret-key-change-me';
    }

    public function generateToken(array $payload): string
    {
        $issuedAt = time();
        $expire = $issuedAt + 3600; // 1 hora

        $token = [
            'iat' => $issuedAt,
            'exp' => $expire,
            'data' => $payload
        ];

        return JWT::encode($token, $this->secretKey, $this->algorithm);
    }

    public function validateToken(string $token): ?array
    {
        try {
            $decoded = JWT::decode($token, new Key($this->secretKey, $this->algorithm));
            return (array) $decoded->data;
        } catch (\Exception $e) {
            return null;
        }
    }
}
```

**Passo 3:** Criar middleware de autenticação
```php
// src/Middleware/AuthMiddleware.php
<?php
declare(strict_types=1);

namespace App\Middleware;

use Psr\Http\Message\ResponseInterface as Response;
use Psr\Http\Message\ServerRequestInterface as Request;
use Psr\Http\Server\RequestHandlerInterface as RequestHandler;
use Slim\Psr7\Response as SlimResponse;
use App\Service\AuthService;

class AuthMiddleware
{
    private AuthService $authService;

    public function __construct(AuthService $authService)
    {
        $this->authService = $authService;
    }

    public function __invoke(Request $request, RequestHandler $handler): Response
    {
        $authHeader = $request->getHeaderLine('Authorization');

        if (empty($authHeader)) {
            return $this->unauthorizedResponse('Token não fornecido');
        }

        $token = str_replace('Bearer ', '', $authHeader);
        $userData = $this->authService->validateToken($token);

        if (!$userData) {
            return $this->unauthorizedResponse('Token inválido');
        }

        // Adicionar dados do usuário na request
        $request = $request->withAttribute('user', $userData);

        return $handler->handle($request);
    }

    private function unauthorizedResponse(string $message): Response
    {
        $response = new SlimResponse();
        $response->getBody()->write(json_encode(['error' => $message]));

        return $response
            ->withHeader('Content-Type', 'application/json')
            ->withStatus(401);
    }
}
```

**Passo 4:** Aplicar middleware nas rotas protegidas
```php
// public/index.php - Modificar rotas
use App\Middleware\AuthMiddleware;

$app->group('/usuarios', function (Group $group) {
    $group->get('/procurar/{id}', UsuarioProcurarAction::class);
    $group->get('/listar', UsuarioListarAction::class);
    $group->post('/incluir', UsuarioIncluirAction::class);
    $group->put('/alterar/{id}', UsuarioAlterarAction::class);
    $group->delete('/excluir/{id}', UsuarioExcluirAction::class);
})->add(AuthMiddleware::class);
```

**Passo 5:** Criar endpoint de login
```php
// src/Action/Auth/LoginAction.php
<?php
declare(strict_types=1);

namespace App\Action\Auth;

use Psr\Http\Message\ResponseInterface as Response;
use App\Action\Action;
use App\Service\AuthService;

class LoginAction extends Action
{
    private AuthService $authService;

    public function __construct(AuthService $authService)
    {
        $this->authService = $authService;
    }

    protected function action(): Response
    {
        $data = $this->getFormData();

        // NOTA: Implementar validação real de usuário/senha
        // Este é apenas um exemplo
        if (isset($data->username) && isset($data->password)) {
            // Aqui você validaria contra banco de dados
            if ($data->username === 'admin' && $data->password === 'admin123') {
                $token = $this->authService->generateToken([
                    'username' => $data->username,
                    'role' => 'admin'
                ]);

                return $this->respondWithData(['token' => $token]);
            }
        }

        return $this->respondWithData(['error' => 'Credenciais inválidas'], 401);
    }
}
```

**Passo 6:** Adicionar rota de login
```php
// public/index.php
use App\Action\Auth\LoginAction;

$app->post('/auth/login', LoginAction::class);
```

---

### 2.2 Validação Robusta de Inputs

**Passo 1:** Instalar biblioteca de validação
```bash
php composer.phar require respect/validation
```

**Passo 2:** Criar classe de validação
```php
// src/Validation/UsuarioValidator.php
<?php
declare(strict_types=1);

namespace App\Validation;

use Respect\Validation\Validator as v;
use Respect\Validation\Exceptions\ValidationException;

class UsuarioValidator
{
    public static function validateCreate(array $data): array
    {
        $errors = [];

        // Validar nome
        if (!isset($data['ds_nome'])) {
            $errors[] = 'Campo ds_nome é obrigatório';
        } else {
            try {
                v::stringType()
                    ->notEmpty()
                    ->length(3, 100)
                    ->assert($data['ds_nome']);
            } catch (ValidationException $e) {
                $errors[] = 'Nome deve ter entre 3 e 100 caracteres';
            }
        }

        return $errors;
    }

    public static function validateUpdate(array $data): array
    {
        return self::validateCreate($data);
    }
}
```

**Passo 3:** Usar validação nas Actions
```php
// src/Action/Usuario/UsuarioIncluirAction.php
use App\Validation\UsuarioValidator;

protected function action(): Response
{
    $data = $this->getFormData();

    // Validar dados
    $errors = UsuarioValidator::validateCreate((array)$data);
    if (!empty($errors)) {
        return $this->respondWithData(['errors' => $errors], 400);
    }

    $objUsuario = $this->getUsuarioService()->inserirUsuario($data);

    return $this->respondWithData($objUsuario, 201);
}
```

---

### 2.3 Implementar Rate Limiting

**Passo 1:** Instalar dependência
```bash
php composer.phar require symfony/rate-limiter
php composer.phar require symfony/cache
```

**Passo 2:** Criar middleware de rate limiting
```php
// src/Middleware/RateLimitMiddleware.php
<?php
declare(strict_types=1);

namespace App\Middleware;

use Psr\Http\Message\ResponseInterface as Response;
use Psr\Http\Message\ServerRequestInterface as Request;
use Psr\Http\Server\RequestHandlerInterface as RequestHandler;
use Slim\Psr7\Response as SlimResponse;
use Symfony\Component\Cache\Adapter\FilesystemAdapter;
use Symfony\Component\RateLimiter\RateLimiterFactory;
use Symfony\Component\RateLimiter\Storage\CacheStorage;

class RateLimitMiddleware
{
    private RateLimiterFactory $limiter;

    public function __construct()
    {
        $cache = new FilesystemAdapter();
        $storage = new CacheStorage($cache);

        $this->limiter = new RateLimiterFactory([
            'id' => 'api',
            'policy' => 'sliding_window',
            'limit' => 100, // 100 requests
            'interval' => '1 hour',
        ], $storage);
    }

    public function __invoke(Request $request, RequestHandler $handler): Response
    {
        $clientIp = $request->getServerParams()['REMOTE_ADDR'] ?? 'unknown';
        $limiter = $this->limiter->create($clientIp);

        if (!$limiter->consume(1)->isAccepted()) {
            $response = new SlimResponse();
            $response->getBody()->write(json_encode([
                'error' => 'Rate limit exceeded. Try again later.'
            ]));

            return $response
                ->withHeader('Content-Type', 'application/json')
                ->withStatus(429);
        }

        return $handler->handle($request);
    }
}
```

**Passo 3:** Adicionar middleware globalmente
```php
// public/index.php
use App\Middleware\RateLimitMiddleware;

$app->add(new RateLimitMiddleware());
```

---

## 📋 FASE 3: QUALIDADE E TESTES

**Tempo Estimado:** 3-4 dias
**Complexidade:** Média
**Impacto:** Alto

### 3.1 Expandir Cobertura de Testes

**Criar teste para UsuarioMemoryRepository:**
```php
// test/Domain/Repository/UsuarioMemoryRepositoryTest.php
<?php
declare(strict_types=1);

namespace Test\Domain\Repository;

use Test\TestCase;
use App\Domain\Repository\UsuarioMemoryRepository;
use App\Domain\Model\Usuario;

class UsuarioMemoryRepositoryTest extends TestCase
{
    private UsuarioMemoryRepository $repository;

    protected function setUp(): void
    {
        parent::setUp();
        $this->repository = new UsuarioMemoryRepository();
    }

    public function testFindAll()
    {
        $usuarios = $this->repository->findAll();
        $this->assertIsArray($usuarios);
        $this->assertCount(5, $usuarios);
    }

    public function testFindUsuarioById()
    {
        $usuario = $this->repository->findUsuarioById(1);
        $this->assertInstanceOf(Usuario::class, $usuario);
        $this->assertEquals('Bill Gates', $usuario->getDsNome());
    }

    public function testFindUsuarioByIdNotFound()
    {
        $this->expectException(\Exception::class);
        $this->repository->findUsuarioById(999);
    }

    public function testInsert()
    {
        $usuario = $this->repository->insert(['ds_nome' => 'Test User']);
        $this->assertInstanceOf(Usuario::class, $usuario);
        $this->assertEquals('Test User', $usuario->getDsNome());
        $this->assertCount(6, $this->repository->findAll());
    }

    public function testUpdate()
    {
        $result = $this->repository->update(1, ['ds_nome' => 'Updated Name']);
        $this->assertTrue($result);
        $usuario = $this->repository->findUsuarioById(1);
        $this->assertEquals('Updated Name', $usuario->getDsNome());
    }

    public function testDelete()
    {
        $result = $this->repository->delete(1);
        $this->assertTrue($result);
        $this->assertCount(4, $this->repository->findAll());
    }
}
```

**Criar testes de integração para Actions:**
```php
// test/Action/Usuario/UsuarioListarActionTest.php
<?php
declare(strict_types=1);

namespace Test\Action\Usuario;

use Test\TestCase;
use Slim\Psr7\Factory\ServerRequestFactory;

class UsuarioListarActionTest extends TestCase
{
    public function testListarUsuarios()
    {
        $app = $this->getAppInstance();

        $request = (new ServerRequestFactory())->createServerRequest('GET', '/usuarios/listar');
        $response = $app->handle($request);

        $this->assertEquals(200, $response->getStatusCode());

        $body = (string) $response->getBody();
        $data = json_decode($body, true);

        $this->assertIsArray($data);
        $this->assertArrayHasKey('data', $data);
        $this->assertCount(5, $data['data']);
    }
}
```

---

### 3.2 Padronizar Nomenclatura

**Script de refatoração:**
```bash
# Criar backup antes
git add -A
git commit -m "Backup antes de refatoração"

# Substituições globais (use com cuidado)
# Exemplo: renomear ds_nome para nome
find src -type f -name "*.php" -exec sed -i 's/ds_nome/nome/g' {} +
```

**Sugestões:**
- `ds_nome` → `nome` ou `name`
- `$arrUsuarios` → `$usuarios`
- `$objUsuario` → `$usuario`
- `$sn_test` → `$isTest`

---

## 📋 FASE 4: DOCUMENTAÇÃO

**Tempo Estimado:** 2 dias
**Complexidade:** Baixa
**Impacto:** Médio

### 4.1 Adicionar OpenAPI/Swagger

**Passo 1:** Instalar dependência
```bash
php composer.phar require darkaonline/swagger-lume
```

**Passo 2:** Criar arquivo OpenAPI
```yaml
# docs/openapi.yaml
openapi: 3.0.0
info:
  title: PHP DI Exemplo API
  description: API de gerenciamento de usuários
  version: 1.0.0

servers:
  - url: http://localhost:8080
    description: Servidor de desenvolvimento

paths:
  /usuarios/listar:
    get:
      summary: Lista todos os usuários
      tags:
        - Usuários
      responses:
        '200':
          description: Lista de usuários
          content:
            application/json:
              schema:
                type: object
                properties:
                  statusCode:
                    type: integer
                  data:
                    type: array
                    items:
                      $ref: '#/components/schemas/Usuario'

  /usuarios/procurar/{id}:
    get:
      summary: Busca usuário por ID
      tags:
        - Usuários
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: Usuário encontrado
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Usuario'
        '404':
          description: Usuário não encontrado

  /usuarios/incluir:
    post:
      summary: Cria novo usuário
      tags:
        - Usuários
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                ds_nome:
                  type: string
                  minLength: 3
                  maxLength: 100
      responses:
        '201':
          description: Usuário criado
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Usuario'

components:
  schemas:
    Usuario:
      type: object
      properties:
        id:
          type: integer
        ds_nome:
          type: string
```

**Passo 3:** Servir documentação
```php
// public/index.php
$app->get('/docs', function ($request, $response) {
    $html = file_get_contents(__DIR__ . '/../docs/swagger-ui.html');
    $response->getBody()->write($html);
    return $response;
});
```

---

## 📋 FASE 5: INFRAESTRUTURA

**Tempo Estimado:** 3-5 dias
**Complexidade:** Alta
**Impacto:** Alto

### 5.1 Migrar para PostgreSQL

**Passo 1:** Instalar driver
```bash
php composer.phar require "doctrine/dbal:^3.0"
```

**Passo 2:** Atualizar configuração
```php
// src/Config/settings.php
return [
    'settings' => [
        'doctrine' => [
            'dev_mode' => true,
            'cache_dir' => __DIR__ . '/../../var/cache/doctrine',
            'metadata_dirs' => [__DIR__ . '/../Domain/Model'],
            'connection' => [
                'driver' => 'pdo_pgsql',
                'host' => getenv('DB_HOST') ?: 'localhost',
                'port' => getenv('DB_PORT') ?: 5432,
                'dbname' => getenv('DB_NAME') ?: 'php_di_exemplo',
                'user' => getenv('DB_USER') ?: 'postgres',
                'password' => getenv('DB_PASSWORD') ?: 'postgres',
                'charset' => 'utf8'
            ]
        ]
    ]
];
```

**Passo 3:** Docker Compose
```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "8080:8080"
    volumes:
      - .:/usr/src/myapp
    environment:
      DB_HOST: postgres
      DB_NAME: php_di_exemplo
      DB_USER: postgres
      DB_PASSWORD: postgres
    depends_on:
      - postgres

  postgres:
    image: postgres:14-alpine
    environment:
      POSTGRES_DB: php_di_exemplo
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

---

### 5.2 CI/CD com GitHub Actions

**Criar arquivo de workflow:**
```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v2

    - name: Setup PHP
      uses: shivammathur/setup-php@v2
      with:
        php-version: '8.0'
        extensions: mbstring, pdo, pdo_sqlite

    - name: Install dependencies
      run: |
        php composer.phar install --no-interaction --prefer-dist

    - name: Run tests
      run: |
        php vendor/bin/phpunit --bootstrap ./test/bootstrap.php ./test --coverage-text

    - name: Check code style
      run: |
        php vendor/bin/phpcs --standard=PSR12 src/
```

---

## 📊 CHECKLIST DE VALIDAÇÃO FINAL

Antes de considerar o projeto production-ready, verifique:

### Funcional
- [ ] Todos os endpoints funcionando
- [ ] Validação de inputs implementada
- [ ] Tratamento de erros adequado
- [ ] Logging funcionando

### Segurança
- [ ] Autenticação implementada
- [ ] Rate limiting ativo
- [ ] Inputs sanitizados
- [ ] Headers de segurança configurados

### Qualidade
- [ ] Cobertura de testes > 70%
- [ ] Código padronizado (PSR-12)
- [ ] Sem bugs conhecidos
- [ ] Documentação completa

### Infraestrutura
- [ ] Banco de dados robusto
- [ ] CI/CD configurado
- [ ] Monitoramento básico
- [ ] Backup automatizado

---

## 🎓 Recursos Adicionais

### Documentação
- [Slim Framework](https://www.slimframework.com/)
- [PHP-DI](https://php-di.org/)
- [Doctrine ORM](https://www.doctrine-project.org/projects/orm.html)

### Ferramentas
- [PHPStan](https://phpstan.org/) - Análise estática
- [PHP CS Fixer](https://github.com/FriendsOfPHP/PHP-CS-Fixer) - Code style
- [PHPUnit](https://phpunit.de/) - Testes

---

**Boas práticas para aplicar melhorias:**
1. ✅ Faça um branch para cada fase
2. ✅ Teste cada mudança antes de prosseguir
3. ✅ Documente decisões importantes
4. ✅ Faça commits pequenos e descritivos
5. ✅ Solicite code review quando possível

---

**Última Atualização:** 18/10/2025
**Versão:** 1.0
**Mantido por:** Time de Desenvolvimento

