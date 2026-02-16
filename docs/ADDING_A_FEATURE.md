# How to add a new feature (TypeORM)

To add a new entity/feature, use TypeORM entities and the existing Repository → Service → Routes layers.

## Example: adding an "Items" resource

### 1. Entity (TypeORM)

**`src/entities/Item.ts`**
```ts
import { Entity, PrimaryGeneratedColumn, Column } from "typeorm";

@Entity("Items")
export class Item {
  @PrimaryGeneratedColumn()
  id!: number;

  @Column({ type: "nvarchar", length: 255 })
  name!: string;
}
```

Register the entity in **`src/db/data-source.ts`** (add to the `entities` array):

```ts
import { Item } from "../entities/Item.js";

export const AppDataSource = new DataSource({
  // ...existing options...
  entities: [Item],
  // ...
});
```

### 2. Repository (DB access via TypeORM)

**`src/repositories/items.repository.ts`**
```ts
import type { Repository } from "typeorm";
import type { Item } from "../entities/Item.js";

export type { Item };

export interface IItemsRepository {
  findAll(): Promise<Item[]>;
  findById(id: number): Promise<Item | null>;
}

export class ItemsRepository implements IItemsRepository {
  constructor(private readonly repo: Repository<Item>) {}

  async findAll(): Promise<Item[]> {
    return this.repo.find({ order: { id: "ASC" } });
  }

  async findById(id: number): Promise<Item | null> {
    return this.repo.findOne({ where: { id } });
  }
}
```

Export in **`src/repositories/index.ts`**:  
`export { ItemsRepository, type IItemsRepository, type Item } from "./items.repository.js";`

### 3. Service (business logic)

**`src/services/items.service.ts`**
```ts
import type { IItemsRepository, Item } from "../repositories/index.js";

export interface IItemsService {
  list(): Promise<Item[]>;
  get(id: number): Promise<Item | null>;
}

export class ItemsService implements IItemsService {
  constructor(private readonly itemsRepository: IItemsRepository) {}
  async list(): Promise<Item[]> {
    return this.itemsRepository.findAll();
  }
  async get(id: number): Promise<Item | null> {
    return this.itemsRepository.findById(id);
  }
}
```

Export in **`src/services/index.ts`**.

### 4. Routes (HTTP)

**`src/routes/items.routes.ts`**
```ts
import { Router, type Request, type Response } from "express";
import type { IItemsService } from "../services/index.js";

export function createItemsRoutes(itemsService: IItemsService): Router {
  const router = Router();
  router.get("/", async (_req: Request, res: Response) => {
    const items = await itemsService.list();
    res.json(items);
  });
  router.get("/:id", async (req: Request, res: Response) => {
    const id = parseInt(req.params.id, 10);
    const item = await itemsService.get(id);
    if (!item) return res.status(404).json({ error: "Not found" });
    res.json(item);
  });
  return router;
}
```

Export in **`src/routes/index.ts`**:  
`export { createItemsRoutes } from "./items.routes.js";`

### 5. Wire in App and Server

**`src/app.ts`**  
- Add parameter: `itemsService: IItemsService`  
- Add: `app.use("/items", createItemsRoutes(itemsService));`

**`src/server.ts`**  
- Get repository: `const itemRepo = dataSource.getRepository(Item);`  
- Create: `const itemsRepository = new ItemsRepository(itemRepo);`  
- Create: `const itemsService = new ItemsService(itemsRepository);`  
- Pass to `createApp`: `createApp(healthService, itemsService)` (and update the signature in `app.ts`).

**Creating the table:** Either run migrations (TypeORM migrations) or set `synchronize: true` in development so TypeORM creates the table from the entity. For production, use migrations.

That’s it. Same pattern for any new resource: Entity → Repository → Service → Routes → wire in `app` and `server`.
