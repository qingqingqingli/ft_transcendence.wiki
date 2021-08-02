### introductions
- For integrating with SQL and NoSQL databases, Nest provides the `@nestjs/typeorm` package. Nest uses TypeORM because it's the most mature `Object Relational Mapper` (`ORM`) available for TypeScript. Since it's written in TypeScript, it integrates well with the Nest framework.

### Configuration

- Either forRoot() or `ormconfig.json` can be used to configure the connection.
- Once this is done, the TypeORM Connection and EntityManager objects will be available to inject across the entire project (without needing to import any modules).

```typescript
@Module({
  imports: [
    TypeOrmModule.forRoot({
      type: 'mysql',
      host: 'localhost',
      port: 3306,
      username: 'root',
      password: 'root',
      database: 'test',
      entities: [],
      synchronize: true,
    }),
  ],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {
  constructor(private connection: Connection) {}
}
```

### Entities

- An entity is a collection of fields and associated database operations. It is used to map database table and its fields with the entities and its attributes.
- `@Entity()` decorator class is used to represent that the class is an entity
- `PrimaryGeneratedColumn()` decorator class is used to represent that the id column is the primary key column of the entity.
- `Column()` decorator class is used to represent other columns.
- `nullable` means that a field does not necessarily need value

> Example
```typescript
import { Entity, Column, PrimaryGeneratedColumn } from 'typeorm';

@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  firstName: string;

  @Column({nullable: true})
  lastName: string;

  @Column({ default: true })
  isActive: boolean;
}
```

### Relationship between two or more models

- A `relationship`, in the context of databases, is a situation that exists between two relational database tables when one table has a foreign key that references the primary key of the other table. Relationships allow relational databases to split and store data in different tables while linking disparate data items.

### One-to-one relations

- One-to-one is a relation where `A` contains only one instance of `B`, and `B` contains only one instance of `A`. For example `User` and `Profile` entities. User can have only a single profile, and a single profile is owned by only a single user.

- `@JoinColumn()` is required and must be set only on one side of the relation. The database with this will contain a `relation id`, which is the foreign key to target entity table.

- There is also the possibility of making the relation bi-directional.

### OnDelete

- There is also the possibility of making the relation bi-directional. With the option to `CASCADE` on delete, when you delete on one side, the other side is also deleted. `@ManyToMany` relationships has `CASCADE` on delete automatically. As the relation table between the two entities will be deleted.

[![on_delete](https://github.com/qingqingqingli/ft_transcendence/wiki/images/on_delete.png)](https://github.com/qingqingqingli/ft_transcendence/wiki/TypeORM)

### Examples

[![typeorm_example](https://github.com/qingqingqingli/ft_transcendence/wiki/images/typeorm_example.png)](https://github.com/qingqingqingli/ft_transcendence/wiki/TypeORM)


> `contact-info.entity.ts`

```TypeScript
@Entity()
export class ContactInfo {
	@PrimaryGeneratedColumn()
	id: number;

	@Column({nullableL: true})
	phone: string;

	@Column()
	email: string;

	@Column()
	employeeId: number;

	@OneToOne(() => Employee, employee => employee.contactInfo, {onDelete: 'CASCADE'})
	@JoinColumn()
	employee: Employee
}
```

> `employee.entity.ts`

```TypeScript
@Entity()
export class Employee {
	@PrimaryGeneratedColumn()
	id: number;

	@Column()
	name: string;

	@ManyToOne(() => Employee, employee => employee.directReports, {onDelete: 'SET NULL'})
	manager: Employee;

	@OneToMany(() => Employee, employee => employee.manager)
	directReports: Employee[];

	@OneToOne(() => ContactInfo, contactInfo => contactInfo.employee)
	contactInfo: ContactInfo

	@OneToMany(() => Task, task => task.employee)
	tasks: Task[];

	@ManyToMany(() => Meeting, meeting => meeting.attendees)
	@JoinTable()
	meetings: Meeting[];
}
```

> `task.entity.ts`

```TypeScript
@Entity()
export class Task {
	@PrimaryGeneratedColumn()
	id: number;

	@Column()
	name: string;

	@ManyToOne(() => Employee, employee => employee.tasks, {onDelete: 'SET NULL})
	employee: Employee;
}
```

> `meeting.entity.ts`

```TypeScript
@Entity()
export class Meeting {
	@PrimaryGeneratedColumn()
	id: number;

	@Column()
	zoomUrl: string;

	@ManyToMany(() => Employee, employee => employee.meetings)
	attendees: Employee[];
}
```


### Resources

- [TypeORM With NEST JS Basic Tutorial](https://codersera.com/blog/typeorm-with-nest-js-tutorial/)
- [TypeORM Relations Tutorial](https://www.youtube.com/watch?v=rKgZLVgdvAY&list=PL-tpPBxJEeKjePKYB5imUTF5omlalJE_J&index=19)
