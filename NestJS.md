### Introduction

- NestJS is a framework for building efficient, scalable `Node.js` server-side application.
- It is built and fully supports `TypeScript` and pure `JavaScript`. It combines elements of `OOP` (Object Oriented Programming), `FP` (Functional Programming), and `FRP` (Functional Reactive Programming).
- Under the hood, NestJS use HTTP server frameworks like `Express`(default) and `Fastify`. Nest aims to be playform-agnostic, which makes it possible to create reusable logical parts that developers can take advantage of across several different types of applications.

### Core starter files

- `app.controller.ts`: A basic controller with a single route.
- `app.controller.spec.ts`: The unit tests for the controller.
- `app.module.ts`: The root module of the application.
- `app.service.ts`: A basic service with a single method.
- `main.ts`: The entry file of the application which uses the core function NestFactory to create a Nest application instance.

> First step in `main.ts` to bootstrap the application

```TypeScript
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  // create an application object, which provides a set of methods
  const app = await NestFactory.create(AppModule);
  // start up HTTP listener, which lets the application await inbound HTTP requests
  await app.listen(3000);
}
bootstrap();

```

### Controllers (handle incoming client requests)

- Controllers are responsible for handling incoming `requests` and returning `responses` to the client.
- A controller's purpose is to receive specific requests for the application. The routing mechanism controls which controller receives which requests. Frequently, each controller has more than one route, and different routes can perform different actions.
- In order to create a basic controller, we use `classes` and `decorators`(`@Controller()`). `Decorators` associate classes with required metadata and enable Nest to create a routing map (tie requests to the corresponding controllers).
- Routing:
	- Using a path prefix in a `@Controller()` decorator allows us to easily group a set of related routes, and minimize repetitive code.

> Example of routing in `cats.controller.ts`

```TypeScript
import { Controller, Get } from '@nestjs/common';

// all routes with `/cats` will be handled by this set
@Controller('cats')
export class CatsController {
  @Get()
  findAll(): string {
    return 'This action returns all cats';
  }
}
```

- `@Get()`
	- It tells Nest to create a handler for a specific endpoint for HTTP requests. This endpoint corresponds to the HTTP request method (GET) and the route path.
	- Additional path prefix can be added in the decorator. For example, a path prefix of customers combined with the decorator `@Get('profile')`would produce a route mapping for requests like `GET /customers/profile`

- `findAll()`
	- When a GET request is made to this endpoint, Nest routes the request to our user-defined `findAll()` method.
	- The method name we choose here is completely arbitrary. We obviously must declare a method to bind the route to, but Nest doesn't attach any significance to the method name chosen.
	- This method will return a `200` status code and the associated response, which in this case is just a string.

- Two options for how Nest manipulating responses (return value in controller)
	- The standard and recommended option is the built-in method.
	- When a request handler returns a `JavaScript object or array`, it will automatically be serialized to `JSON`.
	- When it returns a `JavaScript primitive type` (e.g., string, number, boolean), however, Nest will send just the value without attempting to serialize it.
	- It is also possible to use library-specific(e.g., `Express`) option, which uses the native response handling methods exposed by that object.

### Request object

> Example of a request handler within a route
```typescript
@Controller('test')
export class AppController {
	constructor(private readonly appService: AppService) {}

	@Get(':id')
	@Header('Custom-Header', 'test')
	@HttpCode(201)
	getHello2(@Req() request, @Param() params): string {
		console.log(params.id);
		console.log(request.headers);
		return this.appService.getHello2();
	}
}
```

- `@Get(':id')` allows for dynamic parameter tokens in the path. Route parameters declared in this way can be accessed using the `@Param()` decorator, which should be added to the method signature.
- `@HttpCode(201)` gives the option to set custom status code.
- `@Req() request`. We can access the request object by instructing Nest to inject it by adding the `@Req()` decorator to the handler's signature.
- Nest provides decorators for all the standard HTTP methods: `@Get()`, `@Post()`, `@Put()`, `@Delete()`, `@Patch()`, `@Options()`, and `@Head()`. In addition, `@All()` defines an endpoint that handles all of them.
- `@Header('Custom-Header', 'test')` decorator specifies a custom response header.

### Providers

- The main idea of a provider is that it can be injected as dependency; this means objects can create various relationships with each other.
- These are injectable functions that can be used by controllers to perform certain actions. **`Controllers` are like the main files and `providers` are function definition files.**
- `Provider registration`: After we have defined a provider, and we have a consumer of that service, we need to register the service with Nest so that it can perform the injection. We do this by editing our module file and adding the service to the providers array of the `@Module()` decorator.
- File structure:

[![nest_file_structure](https://github.com/qingqingqingli/ft_transcendence/wiki/images/nest_file_structure.png)](https://github.com/qingqingqingli/ft_transcendence/wiki/TypeScript)


> `cats.service.ts`: CatsService is a basic class with one property and two methods. It uses the `@Injectable()` decorator which declares this class to be managed by the Nest IoC container.

```typescript
import { Injectable } from '@nestjs/common';
import { Cat } from './interfaces/cat.interface';

@Injectable()
export class CatsService {
  private readonly cats: Cat[] = [];

  create(cat: Cat) {
    this.cats.push(cat);
  }

  findAll(): Cat[] {
    return this.cats;
  }
}
```

> `interfaces/cat.interface.ts`:

```typescript
export interface Cat {
  name: string;
  age: number;
  breed: string;
}
```

> `cats.controller.ts`: The CatsService is injected through the class constructor. Notice the use of the private syntax. This shorthand allows us to both declare and initialize the catsService member immediately in the same location.

```typescript
import { Controller, Get, Post, Body } from '@nestjs/common';
import { CreateCatDto } from './dto/create-cat.dto';
import { CatsService } from './cats.service';
import { Cat } from './interfaces/cat.interface';

@Controller('cats')
export class CatsController {
  constructor(private catsService: CatsService) {}

  @Post()
  async create(@Body() createCatDto: CreateCatDto) {
    this.catsService.create(createCatDto);
  }

  @Get()
  async findAll(): Promise<Cat[]> {
    return this.catsService.findAll();
  }
}
```

### Module
- With only the controller file, Nest still doesn't know that it exists and won't create an instance of this class. Controllers always belong to a module and needs to be included in the `controllers` array within the `@Module()` decorator.
- `@Module` decorator attaches the metadata to the module class, so Nest can know which controllers have to be mounted.
- Each application has at least one module, a `root module`. Modules are strongly recommended as an effective way to organize your components. Thus, for most applications, the resulting architecture will employ multiple modules, each encapsulating a closely related set of capabilities.
- The `@Module()` decorator takes a single object whose properties describe the module:
	- `providers`: the providers that will be instantiated by the Nest injector and that may be shared at least across this module.
	- `controllers`: the set of controllers defined in this module which have to be instantiated.
	- `imports`: the list of imported modules that export the providers which are required in this module.
	- `exports`: the subset of providers that are provided by this module and should be available in other modules which import this module.
- **The module encapsulates providers by default.** This means that it's impossible to inject providers that are neither directly part of the current module nor exported from the imported modules. Thus, you may consider the exported providers from a module as the module's public interface, or API.
- A `feature module` simply organizes code relevant for a specific feature, keeping code organized and establishing clear boundaries.

### Pro-tip

- Organise components in separate modules. Keep each module in its own dedicated directory.
- Since Nest enables the possibility to design and organize dependencies in a more OO-way, we strongly recommend following the [SOLID](https://en.wikipedia.org/wiki/SOLID) principles.
- Generate a `module` (`$ nest g mo cats`) to keep code organized and establish clear boundaries (grouping related components)
  Generate a `controller` (`$ nest g co cats`) to define CRUD routes (or queries/mutations for GraphQL applications)
- To create a `service` using the CLI, simply execute the `$ nest g service cats` command.
