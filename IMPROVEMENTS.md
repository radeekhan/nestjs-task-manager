# Production Improvement Guide

Step-by-step guide to bring this NestJS task management API to production grade. Follow in order — earlier steps unblock later ones.

---

## Step 1 — Fix Hardcoded JWT Secret (CRITICAL)

**Files:** `src/auth/auth.module.ts`, `src/auth/jwt.strategy.ts`

The JWT secret is hardcoded as `'secret'`. Anyone with access to the code can forge valid tokens.

### `src/auth/auth.module.ts`
Replace:
```typescript
JwtModule.register({
  secret: 'secret',
  signOptions: { expiresIn: 3600 },
}),
```
With:
```typescript
JwtModule.registerAsync({
  imports: [ConfigModule],
  inject: [ConfigService],
  useFactory: (configService: ConfigService) => ({
    secret: configService.get<string>('JWT_SECRET'),
    signOptions: { expiresIn: 3600 },
  }),
}),
```

Also add `ConfigModule` to the `imports` array of `AuthModule`.

### `src/auth/jwt.strategy.ts`
Replace:
```typescript
constructor(private userRepository: UserRepository) {
  super({
    secretOrKey: 'secret',
    jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
  });
}
```
With:
```typescript
constructor(
  private configService: ConfigService,
  private userRepository: UserRepository,
) {
  super({
    secretOrKey: configService.get<string>('JWT_SECRET'),
    jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
  });
}
```

Make sure `JWT_SECRET` is set in your `.env.stage.dev` and `.env.stage.prod` files.

---

## Step 2 — Disable `synchronize: true` (CRITICAL)

**File:** `src/app.module.ts`

`synchronize: true` auto-applies schema changes on startup. In production this can **silently drop columns** and cause data loss.

Replace:
```typescript
synchronize: true,
```
With:
```typescript
synchronize: false,
```

Then generate and run migrations instead:
```bash
npm run typeorm migration:generate -- -n InitialSchema
npm run typeorm migration:run
```

Add these scripts to `package.json`:
```json
"typeorm": "typeorm-ts-node-commonjs -d src/data-source.ts",
"migration:generate": "npm run typeorm -- migration:generate src/migrations/$npm_config_name",
"migration:run": "npm run typeorm -- migration:run",
"migration:revert": "npm run typeorm -- migration:revert"
```

Create `src/data-source.ts` with your TypeORM connection config.

---

## Step 3 — Fix Swallowed Errors in User Repository

**File:** `src/auth/users.repository.ts`

The catch block only handles the duplicate-username error. All other DB errors (connection failure, constraint violation, etc.) are silently swallowed.

Replace:
```typescript
try {
  await this.save(user);
} catch (error) {
  if (error.code === '23505') {
    throw new ConflictException(`Username "${username}" already exists`);
  }
}
```
With:
```typescript
try {
  await this.save(user);
} catch (error) {
  if (error.code === '23505') {
    throw new ConflictException(`Username "${username}" already exists`);
  }
  throw error;
}
```

Also remove the unused `NotFoundException` import at the top of the file.

---

## Step 4 — Add Rate Limiting to Auth Endpoints

**File:** `src/app.module.ts`, `src/auth/auth.controller.ts`

Without rate limiting, the signin endpoint is vulnerable to brute force attacks.

Install the package:
```bash
npm install @nestjs/throttler
```

Register globally in `AppModule`:
```typescript
import { ThrottlerModule, ThrottlerGuard } from '@nestjs/throttler';
import { APP_GUARD } from '@nestjs/core';

@Module({
  imports: [
    ThrottlerModule.forRoot([{
      ttl: 60000,  // 1 minute window
      limit: 10,   // max 10 requests per window
    }]),
    // ... other imports
  ],
  providers: [
    {
      provide: APP_GUARD,
      useClass: ThrottlerGuard,
    },
  ],
})
```

Apply stricter limits to auth endpoints in `auth.controller.ts`:
```typescript
import { Throttle } from '@nestjs/throttler';

@Post('/signin')
@Throttle({ default: { limit: 5, ttl: 60000 } })
signIn(...) { ... }
```

---

## Step 5 — Fix REST API Design (updateTaskStatus)

**Files:** `src/tasks/tasks.controller.ts`, `src/tasks/dto/update-task.dto.ts`, `src/tasks/tasks.service.ts`

The current `PATCH /tasks/status` puts the task ID in the request body. The RESTful convention is to put the resource ID in the URL.

### `src/tasks/tasks.controller.ts`
Replace:
```typescript
@Patch('/status')
updateTaskStatus(
  @Body() updateTaskStatusDto: UpdateTaskStatusDto,
  @GetUser() user: User,
): Promise<Task> {
  return this.tasksService.updateTaskStatus(updateTaskStatusDto, user);
}
```
With:
```typescript
@Patch('/:id/status')
updateTaskStatus(
  @Param('id', ParseUUIDPipe) id: string,
  @Body() updateTaskStatusDto: UpdateTaskStatusDto,
  @GetUser() user: User,
): Promise<Task> {
  return this.tasksService.updateTaskStatus(id, updateTaskStatusDto, user);
}
```

### `src/tasks/dto/update-task.dto.ts`
Remove the `id` field:
```typescript
import { IsEnum } from 'class-validator';
import { TaskStatus } from '../task-status.enum';

export class UpdateTaskStatusDto {
  @IsEnum(TaskStatus)
  status: TaskStatus;
}
```

### `src/tasks/tasks.service.ts`
Update the method signature:
```typescript
async updateTaskStatus(
  id: string,
  updateTaskStatusDto: UpdateTaskStatusDto,
  user: User,
): Promise<Task> {
  const task = await this.getTaskById(id, user);
  task.status = updateTaskStatusDto.status;
  await this.taskRepository.save(task);
  return task;
}
```

---

## Step 6 — Fix DTO Validation

**File:** `src/tasks/dto/create-task.dto.ts`

Missing `@IsString()` and `@MaxLength()` — clients can currently send extremely large strings or non-string types.

Replace:
```typescript
import { IsNotEmpty } from 'class-validator';

export class CreateTaskDto {
  @IsNotEmpty()
  title: string;

  @IsNotEmpty()
  description: string;
}
```
With:
```typescript
import { IsNotEmpty, IsString, MaxLength } from 'class-validator';

export class CreateTaskDto {
  @IsString()
  @IsNotEmpty()
  @MaxLength(255)
  title: string;

  @IsString()
  @IsNotEmpty()
  @MaxLength(1000)
  description: string;
}
```

Also fix `src/auth/dto/auth-credentials.dto.ts` — add `@MaxLength` to username:
```typescript
@IsNotEmpty()
@IsString()
@MinLength(4)
@MaxLength(50)
username: string;
```

And add `@MaxLength` to search in `src/tasks/dto/get-tasks-filter.dto.ts`:
```typescript
@IsOptional()
@IsString()
@MaxLength(100)
search?: string;
```

---

## Step 7 — Fix Empty Task Results

**File:** `src/tasks/tasks.repository.ts`

Throwing a `NotFoundException` when no tasks match is wrong — an empty list is a valid result, not an error.

Remove this block entirely:
```typescript
if (tasks.length === 0) {
  throw new NotFoundException('No tasks found matching the criteria');
}
```

The method should simply `return tasks;` — callers will receive an empty array `[]`.

---

## Step 8 — Fix Eager Loading + Password Exposure

**File:** `src/auth/user.entity.ts`

Two issues:
1. `eager: true` on tasks loads all tasks for a user on every user query (N+1 problem)
2. The password hash is not excluded from DB queries by default

Replace:
```typescript
@Column()
password: string;

@OneToMany((_type) => Task, (task) => task.user, { eager: true })
tasks: Task[];
```
With:
```typescript
@Column({ select: false })
password: string;

@OneToMany((_type) => Task, (task) => task.user, { eager: false })
tasks: Task[];
```

**Important:** After adding `select: false` to password, the `signIn` method in `auth.service.ts` needs to explicitly select the password for comparison. Update the user lookup in `users.repository.ts` or `auth.service.ts`:
```typescript
const user = await this.userRepository
  .createQueryBuilder('user')
  .addSelect('user.password')
  .where('user.username = :username', { username })
  .getOne();
```

---

## Step 9 — Add Timestamps to Entities

**Files:** `src/auth/user.entity.ts`, `src/tasks/task.entity.ts`

Add `createdAt` and `updatedAt` to both entities:
```typescript
import { CreateDateColumn, UpdateDateColumn } from 'typeorm';

@CreateDateColumn()
createdAt: Date;

@UpdateDateColumn()
updatedAt: Date;
```

After adding these, generate a new migration (see Step 2).

---

## Step 10 — Fix Port & Add Graceful Shutdown

**File:** `src/main.ts`

Replace:
```typescript
const port = 3000;
await app.listen(port);
logger.log(`Application listening on port ${port}`);
```
With:
```typescript
const port = process.env.PORT ?? 3000;
await app.listen(port);
logger.log(`Application listening on port ${port}`);

// Graceful shutdown
app.enableShutdownHooks();
```

---

## Step 11 — Add Logging

**Files:** `src/auth/auth.service.ts`, `src/http-exception.filter.ts`

Add a logger to `AuthService` to track failed login attempts:
```typescript
import { Logger } from '@nestjs/common';

@Injectable()
export class AuthService {
  private logger = new Logger('AuthService');

  async signIn(...) {
    ...
    if (user && (await bcrypt.compare(password, user.password))) {
      ...
    } else {
      this.logger.warn(`Failed sign-in attempt for username: ${username}`);
      throw new UnauthorizedException('Please check your credentials');
    }
  }
}
```

Log exceptions in `http-exception.filter.ts`:
```typescript
import { Logger } from '@nestjs/common';

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  private logger = new Logger('ExceptionFilter');

  catch(exception: unknown, host: ArgumentsHost) {
    if (!(exception instanceof HttpException)) {
      this.logger.error('Unhandled exception', exception);
    }
    // ... rest of handler
  }
}
```

---

## Step 12 — Add a Health Check Endpoint

Install:
```bash
npm install @nestjs/terminus
```

Create `src/health/health.controller.ts`:
```typescript
import { Controller, Get } from '@nestjs/common';
import { HealthCheck, HealthCheckService, TypeOrmHealthIndicator } from '@nestjs/terminus';

@Controller('health')
export class HealthController {
  constructor(
    private health: HealthCheckService,
    private db: TypeOrmHealthIndicator,
  ) {}

  @Get()
  @HealthCheck()
  check() {
    return this.health.check([() => this.db.pingCheck('database')]);
  }
}
```

Register it in `AppModule`.

---

## Step 13 — Write Tests

### Unit Tests (create alongside each service)

Example for `src/auth/auth.service.spec.ts`:
```typescript
describe('AuthService', () => {
  let service: AuthService;
  let userRepository: jest.Mocked<UserRepository>;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        AuthService,
        { provide: UserRepository, useValue: { findOne: jest.fn(), createUser: jest.fn() } },
        { provide: JwtService, useValue: { sign: jest.fn().mockReturnValue('token') } },
      ],
    }).compile();
    service = module.get(AuthService);
    userRepository = module.get(UserRepository);
  });

  it('throws UnauthorizedException for wrong password', async () => {
    userRepository.findOne.mockResolvedValue({ username: 'test', password: 'hash' } as any);
    await expect(service.signIn({ username: 'test', password: 'wrong' })).rejects.toThrow(UnauthorizedException);
  });
});
```

### Fix E2E Test (`test/app.e2e-spec.ts`)

Replace the placeholder test with real API tests:
```typescript
it('POST /auth/signup returns 201', () => {
  return request(app.getHttpServer())
    .post('/auth/signup')
    .send({ username: 'testuser', password: 'Test1234!' })
    .expect(201);
});

it('POST /auth/signin returns accessToken', async () => {
  const res = await request(app.getHttpServer())
    .post('/auth/signin')
    .send({ username: 'testuser', password: 'Test1234!' });
  expect(res.status).toBe(200);
  expect(res.body.data.accessToken).toBeDefined();
});
```

Use a separate test database — set `DB_DATABASE=mycv_test` in a `.env.stage.test` file.

---

## Step 14 — Remove Dead Code

**File:** `src/tasks/tasks.repository.ts`

Remove the unused `removeTask` method:
```typescript
// DELETE THIS - it is never called
async removeTask(id: string): Promise<void> {
  await this.delete(id);
}
```

---

## Priority Checklist

| Step | Issue | Severity |
|------|-------|----------|
| 1 | Fix hardcoded JWT secret | Critical |
| 2 | Disable `synchronize: true` | Critical |
| 3 | Fix swallowed errors | High |
| 4 | Add rate limiting | High |
| 5 | Fix REST API design | High |
| 6 | Fix DTO validation | Medium |
| 7 | Fix empty results | Medium |
| 8 | Fix eager loading + password | High |
| 9 | Add timestamps | Medium |
| 10 | Fix port + graceful shutdown | High |
| 11 | Add logging | High |
| 12 | Add health check | Medium |
| 13 | Write tests | Critical |
| 14 | Remove dead code | Low |