# Backend Database Templates

## `src/db/db-utils.ts`
```typescript
import Decimal from 'decimal.js'
import { customType } from 'drizzle-orm/pg-core'

export const currency = customType<{ data: number; driverData: string; columnType: 'numeric' }>({
	dataType() { return 'numeric(10,2)' },
	fromDriver(value: string): number { return Number(value) },
	toDriver(value: number): string { return Decimal(value).toFixed(2, Decimal.ROUND_HALF_EVEN) },
})

export const datetime = customType<{ data: number; driverData: string }>({
	dataType() { return 'timestamp' },
	fromDriver(value: string): number { return Date.parse(value) },
	toDriver(value: number): string { return new Date(value).toISOString() },
})
```

## `src/db/columns-helpers.ts`
```typescript
import { sql } from 'drizzle-orm'
import { datetime } from './db-utils'

export const timestamps = {
	createdAt: datetime('created_at').notNull().default(sql`now()`),
	updatedAt: datetime('updated_at').notNull().default(sql`now()`),
}
```

## `src/db/db.ts`
```typescript
import { sql } from 'drizzle-orm'
import { drizzle } from 'drizzle-orm/postgres-js'
import postgres from 'postgres'
import * as schema from './schema'

export type DB = ReturnType<typeof createDb>

export function createDb(args: { connectionString: string }) {
	const client = postgres(args.connectionString)
	return drizzle(client, { schema, logger: false })
}

class DbManager {
	private db: DB | null = null

	async connect(connectionString: string): Promise<DB> {
		if (!this.db) {
			console.log('Connecting to database...', connectionString)
			this.db = createDb({ connectionString })
			await this.db.execute(sql`select 1`)
		}
		return this.db
	}

	getDb(): DB {
		if (!this.db) throw new Error('Database not connected. Call connect() first.')
		return this.db
	}
}

export const dbManager = new DbManager()
```

## `src/db/data-models/common.ts`
```typescript
import { z } from 'zod'

export const DatetimeSchema = z.number().int()
```

## `src/db/data-models/users.ts`
```typescript
import { z } from 'zod'
import { DatetimeSchema } from './common'

export const notificationSettingsSchema = z.object({
	enabled: z.boolean().default(true),
	maxPerDay: z.number().int().default(1),
	quietHours: z.object({ start: z.string(), end: z.string() }).default({ start: '22:00', end: '08:00' }),
})

export const privacySettingsSchema = z.object({
	dataRetentionDays: z.number().int().optional(),
})

export const userSchema = z.object({
	id: z.string(),
	name: z.string(),
	email: z.string().nullish(),
	photoUrl: z.string().nullish(),
	notificationSettings: notificationSettingsSchema,
	privacySettings: privacySettingsSchema,
	createdAt: DatetimeSchema,
	updatedAt: DatetimeSchema,
})

export const newUserSchema = userSchema.omit({ id: true, createdAt: true, updatedAt: true }).extend({
	id: z.string().optional(),
})
export const updateUserSchema = userSchema.omit({ id: true, createdAt: true, updatedAt: true }).partial()

export type NotificationSettings = z.infer<typeof notificationSettingsSchema>
export type PrivacySettings = z.infer<typeof privacySettingsSchema>
export type User = z.infer<typeof userSchema>
export type NewUser = z.infer<typeof newUserSchema>
export type UpdateUser = z.infer<typeof updateUserSchema>
```

## `src/db/data-models/user-auth.ts`
```typescript
import { z } from 'zod'
import { DatetimeSchema } from './common'

export const userAuthSchema = z.object({
	id: z.string(),
	email: z.string().nullish(),
	phoneNumber: z.string().nullish(),
	anonymousId: z.string().nullish(),
	locked: z.boolean().default(false),
	lastLoginAt: DatetimeSchema.nullish(),
	userId: z.string(),
	createdAt: DatetimeSchema,
	updatedAt: DatetimeSchema,
})

export const newUserAuthSchema = userAuthSchema.omit({ id: true, createdAt: true, updatedAt: true }).extend({
	id: z.string().optional(),
})
export const updateUserAuthSchema = userAuthSchema.omit({ id: true, createdAt: true, updatedAt: true }).partial()

export type UserAuth = z.infer<typeof userAuthSchema>
export type NewUserAuth = z.infer<typeof newUserAuthSchema>
export type UpdateUserAuth = z.infer<typeof updateUserAuthSchema>
```

## `src/db/data-models/token.ts`
```typescript
import { z } from 'zod'
import { DatetimeSchema } from './common'

export enum TokenType {
	ServicesLink = 'services_link',
	LoginCode = 'login_code',
}

export const tokenSchema = z.object({
	token: z.string(),
	type: z.nativeEnum(TokenType),
	receiverId: z.string(),
	resourceId: z.string(),
	data: z.unknown(),
	expiresAt: DatetimeSchema.nullable().optional(),
	usageCount: z.number().int().nonnegative().default(0),
	lastUsedAt: DatetimeSchema.nullable().optional(),
	createdAt: DatetimeSchema,
})

export const newTokenSchema = tokenSchema.omit({ usageCount: true, lastUsedAt: true, createdAt: true })
export type Token = z.infer<typeof tokenSchema>
export type NewToken = z.infer<typeof newTokenSchema>
```

## `src/db/data-models/files.ts`
```typescript
import { z } from 'zod'
import { DatetimeSchema } from './common'

export enum FileStatus {
	Pending = 'pending',
	Uploading = 'uploading',
	Processing = 'processing',
	Active = 'active',
	Failed = 'failed',
}

export const fileSchema = z.object({
	id: z.string(),
	title: z.string().nullish(),
	description: z.string().nullish(),
	altText: z.string().nullish(),
	sourceType: z.string(),
	name: z.string().nullish(),
	ext: z.string().nullish(),
	blurHash: z.string().nullish(),
	thumbLink: z.string().nullish(),
	postLink: z.string().nullish(),
	originalLink: z.string().nullish(),
	fileLink: z.string().nullish(),
	sources: z.array(z.string()).nullish(),
	bucket: z.string(),
	status: z.nativeEnum(FileStatus),
	isPublic: z.boolean().default(false),
	createdBy: z.string().nullish(),
	invalidAfter: z.number().nullish(),
	urlExpiresAt: z.number().nullish(),
	createdAt: DatetimeSchema,
	updatedAt: DatetimeSchema,
})

export type File = z.infer<typeof fileSchema>
export const newFileSchema = fileSchema.omit({ id: true, createdAt: true, updatedAt: true })
export const updateFileSchema = fileSchema.omit({ id: true, createdAt: true, updatedAt: true, bucket: true }).partial()
export type NewFile = z.infer<typeof newFileSchema>
export type UpdateFile = z.infer<typeof updateFileSchema>
```

## `src/db/data-models/push-tokens.ts`
```typescript
import { z } from 'zod'
import { DatetimeSchema } from './common'

export enum DevicePlatform {
	Ios = 'ios',
	Android = 'android',
	Web = 'web',
}

export const pushTokenSchema = z.object({
	id: z.string(),
	userId: z.string(),
	token: z.string(),
	platform: z.nativeEnum(DevicePlatform),
	deviceId: z.string(),
	appVersion: z.string().nullish(),
	lastActiveAt: DatetimeSchema.nullish(),
	createdAt: DatetimeSchema,
	updatedAt: DatetimeSchema,
})

export const newPushTokenSchema = pushTokenSchema.omit({ id: true, createdAt: true, updatedAt: true }).extend({ id: z.string().optional() })
export const updatePushTokenSchema = pushTokenSchema.omit({ id: true, createdAt: true, updatedAt: true }).partial()
export type PushToken = z.infer<typeof pushTokenSchema>
export type NewPushToken = z.infer<typeof newPushTokenSchema>
export type UpdatePushToken = z.infer<typeof updatePushTokenSchema>
```

## `src/db/data-models/notifications.ts`
```typescript
import { z } from 'zod'
import { DatetimeSchema } from './common'

export enum NotificationType {
	General = 'general',
	DailyReminder = 'daily_reminder',
	WeeklySummary = 'weekly_summary',
	FunFact = 'fun_fact',
}

export enum NotificationChannel {
	Push = 'push',
	InApp = 'in_app',
	Both = 'both',
}

export enum NotificationStatus {
	Pending = 'pending',
	Sent = 'sent',
	Delivered = 'delivered',
	Failed = 'failed',
}

export enum NotificationPriority {
	High = 'high',
	Normal = 'normal',
}

export const notificationDataSchema = z.object({
	route: z.string().nullish(),
	params: z.record(z.string(), z.unknown()).nullish(),
})

export const notificationSchema = z.object({
	id: z.string(),
	userId: z.string(),
	type: z.nativeEnum(NotificationType),
	channel: z.nativeEnum(NotificationChannel).default(NotificationChannel.Both),
	priority: z.nativeEnum(NotificationPriority).default(NotificationPriority.Normal),
	title: z.string(),
	body: z.string(),
	imageUrl: z.string().nullish(),
	data: notificationDataSchema.default({}),
	status: z.nativeEnum(NotificationStatus).default(NotificationStatus.Pending),
	readAt: DatetimeSchema.nullish(),
	scheduledAt: DatetimeSchema.nullish(),
	sentAt: DatetimeSchema.nullish(),
	failureReason: z.string().nullish(),
	externalId: z.string().nullish(),
	batchId: z.string().nullish(),
	createdAt: DatetimeSchema,
	updatedAt: DatetimeSchema,
})

export const newNotificationSchema = notificationSchema.omit({ id: true, createdAt: true, updatedAt: true }).extend({ id: z.string().optional() })
export const updateNotificationSchema = notificationSchema.omit({ id: true, createdAt: true, updatedAt: true }).partial()
export type NotificationData = z.infer<typeof notificationDataSchema>
export type Notification = z.infer<typeof notificationSchema>
export type NewNotification = z.infer<typeof newNotificationSchema>
export type UpdateNotification = z.infer<typeof updateNotificationSchema>
```

## `src/db/data-models/key-value-store.ts`
```typescript
import { z } from 'zod'
import { DatetimeSchema } from './common'

export const keyValueSchema = z.object({
	key: z.string(),
	value: z.unknown(),
	lookupKeys: z.array(z.string()).nullish(),
	createdAt: DatetimeSchema,
	updatedAt: DatetimeSchema,
})

export type KeyValue = z.infer<typeof keyValueSchema>
```

## `src/db/schema.ts`
```typescript
import { relations, sql } from 'drizzle-orm'
import { AnyPgColumn, boolean, index, integer, jsonb, pgTable, primaryKey, text, uniqueIndex } from 'drizzle-orm/pg-core'
import { timestamps } from './columns-helpers'
import { FileStatus } from './data-models/files'
import { NotificationChannel, NotificationData, NotificationPriority, NotificationStatus, NotificationType } from './data-models/notifications'
import { DevicePlatform } from './data-models/push-tokens'
import { TokenType } from './data-models/token'
import { NotificationSettings, PrivacySettings } from './data-models/users'
import { datetime } from './db-utils'

/**
 * Key-Value Store — generic config, feature flags, cached data
 */
export const keyValueStore = pgTable(
	'key_value_store',
	{
		key: text('key').notNull(),
		value: jsonb('value').notNull(),
		lookupKeys: text('lookup_keys').array(),
		...timestamps,
	},
	(table) => [
		primaryKey({ columns: [table.key] }),
		index('idx_key_value_store_lookup_keys').on(table.lookupKeys),
	],
)

/**
 * User Authentication — email, phone, anonymous auth records
 */
export const userAuth = pgTable(
	'user_auth',
	{
		id: text('id').primaryKey(),
		email: text('email').unique(),
		phoneNumber: text('phone_number').unique(),
		anonymousId: text('anonymous_id').unique(),
		locked: boolean('locked').notNull().default(false),
		lastLoginAt: datetime('last_login_at'),
		userId: text('user_id').notNull().references(() => users.id),
		...timestamps,
	},
	(t) => [
		uniqueIndex('user_auth_email_ux').on(t.email),
		uniqueIndex('user_auth_phone_number_ux').on(t.phoneNumber),
		uniqueIndex('user_auth_anonymous_id_ux').on(t.anonymousId),
	],
)

/**
 * Users — core user profile
 */
export const users = pgTable(
	'users',
	{
		id: text('id').primaryKey(),
		name: text('display_name').notNull(),
		email: text('email'),
		photoUrl: text('photo_url'),
		notificationSettings: jsonb('notification_settings').$type<NotificationSettings>().notNull().default({
			enabled: true,
			maxPerDay: 1,
			quietHours: { start: '22:00', end: '08:00' },
		}),
		privacySettings: jsonb('privacy_settings').$type<PrivacySettings>().notNull().default({}),
		...timestamps,
	},
	(t) => [index('users_email_ux').on(t.email)],
)

/**
 * Tokens — short-lived tokens for email verification, magic links, etc.
 */
export const tokens = pgTable(
	'tokens',
	{
		token: text('token').notNull().unique(),
		type: text('type').notNull().$type<TokenType>(),
		receiverId: text('receiver_id').notNull(),
		resourceId: text('resource_id').notNull(),
		data: jsonb('data').notNull(),
		expiresAt: datetime('expires_at'),
		usageCount: integer('usage_count').notNull().default(0),
		lastUsedAt: datetime('last_used_at'),
		createdAt: datetime('created_at').notNull().default(sql`now()`),
	},
	(table) => [primaryKey({ columns: [table.type, table.receiverId, table.resourceId] })],
)

/**
 * Files — uploaded file metadata (images, documents, etc.)
 */
export const files = pgTable(
	'files',
	{
		id: text('id').primaryKey(),
		title: text('title'),
		description: text('description'),
		altText: text('alt_text'),
		sourceType: text('source_type').notNull(),
		name: text('name'),
		ext: text('ext'),
		blurHash: text('blur_hash'),
		thumbLink: text('thumb_link'),
		postLink: text('post_link'),
		originalLink: text('original_link'),
		fileLink: text('file_link'),
		sources: text('sources').array(),
		bucket: text('bucket').notNull(),
		status: text('status').notNull().default(FileStatus.Pending).$type<FileStatus>(),
		isPublic: boolean('is_public').notNull().default(false),
		createdBy: text('created_by').references((): AnyPgColumn => users.id, { onDelete: 'set null' }),
		invalidAfter: datetime('invalid_after'),
		urlExpiresAt: datetime('url_expires_at'),
		...timestamps,
	},
	() => [],
)

/**
 * Push Tokens — FCM device tokens for push notifications
 */
export const pushTokens = pgTable(
	'push_tokens',
	{
		id: text('id').primaryKey(),
		userId: text('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
		token: text('token').notNull().unique(),
		platform: text('platform').notNull().$type<DevicePlatform>(),
		deviceId: text('device_id').notNull(),
		appVersion: text('app_version'),
		lastActiveAt: datetime('last_active_at'),
		...timestamps,
	},
	(t) => [
		uniqueIndex('push_tokens_user_device_ux').on(t.userId, t.deviceId),
		index('idx_push_tokens_user_id').on(t.userId),
	],
)

/**
 * Notifications — push & in-app notification log with delivery tracking
 */
export const notifications = pgTable(
	'notifications',
	{
		id: text('id').primaryKey(),
		userId: text('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
		type: text('type').notNull().$type<NotificationType>(),
		channel: text('channel').notNull().$type<NotificationChannel>().default(NotificationChannel.Both),
		priority: text('priority').notNull().$type<NotificationPriority>().default(NotificationPriority.Normal),
		title: text('title').notNull(),
		body: text('body').notNull(),
		imageUrl: text('image_url'),
		data: jsonb('data').$type<NotificationData>().notNull().default({}),
		status: text('status').notNull().$type<NotificationStatus>().default(NotificationStatus.Pending),
		readAt: datetime('read_at'),
		scheduledAt: datetime('scheduled_at'),
		sentAt: datetime('sent_at'),
		failureReason: text('failure_reason'),
		externalId: text('external_id'),
		batchId: text('batch_id'),
		...timestamps,
	},
	(t) => [
		index('idx_notifications_user_created').on(t.userId, t.createdAt),
		index('idx_notifications_user_status').on(t.userId, t.status),
		index('idx_notifications_scheduled_at').on(t.scheduledAt),
	],
)

// ─── Relations ────────────────────────────────────────────────

export const usersRelations = relations(users, ({ one, many }) => ({
	authMethods: many(userAuth),
	files: many(files),
	pushTokens: many(pushTokens),
	notifications: many(notifications),
}))

export const userAuthRelations = relations(userAuth, ({ one }) => ({
	user: one(users, { fields: [userAuth.userId], references: [users.id] }),
}))

export const filesRelations = relations(files, ({ one }) => ({
	creator: one(users, { fields: [files.createdBy], references: [users.id] }),
}))

export const pushTokensRelations = relations(pushTokens, ({ one }) => ({
	user: one(users, { fields: [pushTokens.userId], references: [users.id] }),
}))

export const notificationsRelations = relations(notifications, ({ one }) => ({
	user: one(users, { fields: [notifications.userId], references: [users.id] }),
}))
```

## `src/db/dao/UserDao.ts`
```typescript
import { eq } from 'drizzle-orm'
import { ulid } from 'ulid'
import { NewUser, UpdateUser, User } from '../data-models/users'
import { DB } from '../db'
import { users } from '../schema'

export class UserDao {
	constructor(private db: DB) {}

	async findById(id: string): Promise<User | null> {
		const result = await this.db.query.users.findFirst({ where: eq(users.id, id) })
		return result ?? null
	}

	async findByEmail(email: string): Promise<User | null> {
		const result = await this.db.query.users.findFirst({ where: eq(users.email, email) })
		return result ?? null
	}

	async create(data: NewUser): Promise<User> {
		const id = data.id ?? ulid()
		const [result] = await this.db.insert(users).values({ id, ...data }).returning()
		return result
	}

	async update(id: string, data: UpdateUser): Promise<User | null> {
		const [result] = await this.db.update(users).set({ ...data, updatedAt: Date.now() }).where(eq(users.id, id)).returning()
		return result ?? null
	}

	async delete(id: string): Promise<boolean> {
		const result = await this.db.delete(users).where(eq(users.id, id))
		return (result.rowCount ?? 0) > 0
	}
}
```

## `src/db/dao/UserAuthDao.ts`
```typescript
import { eq } from 'drizzle-orm'
import { ulid } from 'ulid'
import { NewUserAuth, UpdateUserAuth, UserAuth } from '../data-models/user-auth'
import { DB } from '../db'
import { userAuth } from '../schema'

export class UserAuthDao {
	constructor(private db: DB) {}

	async findByUserId(userId: string): Promise<UserAuth | null> {
		const result = await this.db.query.userAuth.findFirst({ where: eq(userAuth.userId, userId) })
		return result ?? null
	}

	async findByEmail(email: string): Promise<UserAuth | null> {
		const result = await this.db.query.userAuth.findFirst({ where: eq(userAuth.email, email) })
		return result ?? null
	}

	async findByPhoneNumber(phoneNumber: string): Promise<UserAuth | null> {
		const result = await this.db.query.userAuth.findFirst({ where: eq(userAuth.phoneNumber, phoneNumber) })
		return result ?? null
	}

	async findByAnonymousId(anonymousId: string): Promise<UserAuth | null> {
		const result = await this.db.query.userAuth.findFirst({ where: eq(userAuth.anonymousId, anonymousId) })
		return result ?? null
	}

	async create(data: NewUserAuth): Promise<UserAuth> {
		const id = data.id ?? ulid()
		const [result] = await this.db.insert(userAuth).values({ id, ...data }).returning()
		return result
	}

	async update(id: string, data: UpdateUserAuth): Promise<UserAuth | null> {
		const [result] = await this.db.update(userAuth).set({ ...data, updatedAt: Date.now() }).where(eq(userAuth.id, id)).returning()
		return result ?? null
	}
}
```

## `src/db/dao/TokenDao.ts`
```typescript
import { and, eq } from 'drizzle-orm'
import { NewToken, Token, TokenType } from '../data-models/token'
import { DB } from '../db'
import { tokens } from '../schema'

export class TokenDao {
	constructor(private db: DB) {}

	async findByTypeAndReceiver(type: TokenType, receiverId: string, resourceId: string): Promise<Token | null> {
		const result = await this.db.query.tokens.findFirst({
			where: and(eq(tokens.type, type), eq(tokens.receiverId, receiverId), eq(tokens.resourceId, resourceId)),
		})
		return result ?? null
	}

	async findByToken(token: string): Promise<Token | null> {
		const result = await this.db.query.tokens.findFirst({ where: eq(tokens.token, token) })
		return result ?? null
	}

	async upsert(data: NewToken): Promise<Token> {
		const [result] = await this.db.insert(tokens).values(data)
			.onConflictDoUpdate({ target: [tokens.type, tokens.receiverId, tokens.resourceId], set: { token: data.token, data: data.data, expiresAt: data.expiresAt } })
			.returning()
		return result
	}

	async delete(type: TokenType, receiverId: string, resourceId: string): Promise<boolean> {
		const result = await this.db.delete(tokens).where(
			and(eq(tokens.type, type), eq(tokens.receiverId, receiverId), eq(tokens.resourceId, resourceId))
		)
		return (result.rowCount ?? 0) > 0
	}

	async incrementUsage(type: TokenType, receiverId: string, resourceId: string): Promise<void> {
		await this.db.update(tokens)
			.set({ usageCount: tokens.usageCount + 1, lastUsedAt: Date.now() } as any)
			.where(and(eq(tokens.type, type), eq(tokens.receiverId, receiverId), eq(tokens.resourceId, resourceId)))
	}
}
```

## `src/db/dao/FileDao.ts`
```typescript
import { eq } from 'drizzle-orm'
import { ulid } from 'ulid'
import { File, NewFile, UpdateFile } from '../data-models/files'
import { DB } from '../db'
import { files } from '../schema'

export class FileDao {
	constructor(private db: DB) {}

	async findById(id: string): Promise<File | null> {
		const result = await this.db.query.files.findFirst({ where: eq(files.id, id) })
		return result ?? null
	}

	async create(data: NewFile): Promise<File> {
		const id = ulid()
		const [result] = await this.db.insert(files).values({ id, ...data }).returning()
		return result
	}

	async update(id: string, data: UpdateFile): Promise<File | null> {
		const [result] = await this.db.update(files).set({ ...data, updatedAt: Date.now() }).where(eq(files.id, id)).returning()
		return result ?? null
	}

	async delete(id: string): Promise<boolean> {
		const result = await this.db.delete(files).where(eq(files.id, id))
		return (result.rowCount ?? 0) > 0
	}
}
```

## `src/db/dao/PushTokensDao.ts`
```typescript
import { and, eq } from 'drizzle-orm'
import { ulid } from 'ulid'
import { NewPushToken, PushToken, UpdatePushToken } from '../data-models/push-tokens'
import { DB } from '../db'
import { pushTokens } from '../schema'

export class PushTokensDao {
	constructor(private db: DB) {}

	async findByUserId(userId: string): Promise<PushToken[]> {
		return this.db.query.pushTokens.findMany({ where: eq(pushTokens.userId, userId) })
	}

	async findByToken(token: string): Promise<PushToken | null> {
		const result = await this.db.query.pushTokens.findFirst({ where: eq(pushTokens.token, token) })
		return result ?? null
	}

	async findByUserAndDevice(userId: string, deviceId: string): Promise<PushToken | null> {
		const result = await this.db.query.pushTokens.findFirst({
			where: and(eq(pushTokens.userId, userId), eq(pushTokens.deviceId, deviceId)),
		})
		return result ?? null
	}

	async upsert(data: NewPushToken): Promise<PushToken> {
		const id = data.id ?? ulid()
		const [result] = await this.db.insert(pushTokens).values({ id, ...data })
			.onConflictDoUpdate({ target: [pushTokens.userId, pushTokens.deviceId], set: { token: data.token, platform: data.platform, appVersion: data.appVersion, lastActiveAt: Date.now(), updatedAt: Date.now() } })
			.returning()
		return result
	}

	async deleteByToken(token: string): Promise<boolean> {
		const result = await this.db.delete(pushTokens).where(eq(pushTokens.token, token))
		return (result.rowCount ?? 0) > 0
	}

	async deleteByUserAndDevice(userId: string, deviceId: string): Promise<boolean> {
		const result = await this.db.delete(pushTokens).where(and(eq(pushTokens.userId, userId), eq(pushTokens.deviceId, deviceId)))
		return (result.rowCount ?? 0) > 0
	}
}
```

## `src/db/dao/NotificationsDao.ts`
```typescript
import { and, desc, eq, gt, isNull } from 'drizzle-orm'
import { ulid } from 'ulid'
import { NewNotification, Notification, NotificationStatus, UpdateNotification } from '../data-models/notifications'
import { DB } from '../db'
import { notifications } from '../schema'

export class NotificationsDao {
	constructor(private db: DB) {}

	async findById(id: string): Promise<Notification | null> {
		const result = await this.db.query.notifications.findFirst({ where: eq(notifications.id, id) })
		return result ?? null
	}

	async findByUserId(userId: string, limit = 20, offset = 0): Promise<Notification[]> {
		return this.db.query.notifications.findMany({
			where: eq(notifications.userId, userId),
			orderBy: [desc(notifications.createdAt)],
			limit,
			offset,
		})
	}

	async countUnread(userId: string): Promise<number> {
		const result = await this.db.query.notifications.findMany({
			where: and(eq(notifications.userId, userId), isNull(notifications.readAt)),
		})
		return result.length
	}

	async findScheduledBefore(timestamp: number): Promise<Notification[]> {
		return this.db.query.notifications.findMany({
			where: and(
				eq(notifications.status, NotificationStatus.Pending),
				gt(notifications.scheduledAt, 0),
			),
		})
	}

	async create(data: NewNotification): Promise<Notification> {
		const id = data.id ?? ulid()
		const [result] = await this.db.insert(notifications).values({ id, ...data }).returning()
		return result
	}

	async update(id: string, data: UpdateNotification): Promise<Notification | null> {
		const [result] = await this.db.update(notifications).set({ ...data, updatedAt: Date.now() }).where(eq(notifications.id, id)).returning()
		return result ?? null
	}

	async markRead(id: string): Promise<boolean> {
		const result = await this.db.update(notifications).set({ readAt: Date.now(), updatedAt: Date.now() }).where(eq(notifications.id, id))
		return (result.rowCount ?? 0) > 0
	}

	async markAllRead(userId: string): Promise<number> {
		const result = await this.db.update(notifications).set({ readAt: Date.now(), updatedAt: Date.now() }).where(and(eq(notifications.userId, userId), isNull(notifications.readAt)))
		return result.rowCount ?? 0
	}
}
```

## `src/db/dao/KeyValueDao.ts`
```typescript
import { eq, sql } from 'drizzle-orm'
import { DB } from '../db'
import { keyValueStore } from '../schema'

export class KeyValueDao {
	constructor(private db: DB) {}

	async get(key: string): Promise<any | null> {
		const result = await this.db.query.keyValueStore.findFirst({ where: eq(keyValueStore.key, key) })
		return result?.value ?? null
	}

	async set(key: string, value: any, lookupKeys?: string[]): Promise<void> {
		await this.db.insert(keyValueStore)
			.values({ key, value, lookupKeys, updatedAt: Date.now(), createdAt: Date.now() })
			.onConflictDoUpdate({ target: keyValueStore.key, set: { value, lookupKeys, updatedAt: Date.now() } })
	}

	async delete(key: string): Promise<boolean> {
		const result = await this.db.delete(keyValueStore).where(eq(keyValueStore.key, key))
		return (result.rowCount ?? 0) > 0
	}
}
```

## `src/db/dao-factory.ts`
```typescript
import { FileDao } from './dao/FileDao'
import { KeyValueDao } from './dao/KeyValueDao'
import { NotificationsDao } from './dao/NotificationsDao'
import { PushTokensDao } from './dao/PushTokensDao'
import { TokenDao } from './dao/TokenDao'
import { UserAuthDao } from './dao/UserAuthDao'
import { UserDao } from './dao/UserDao'
import type { DB } from './db'

export interface AppDAOs {
	readonly userDao: UserDao
	readonly userAuthDao: UserAuthDao
	readonly tokenDao: TokenDao
	readonly fileDao: FileDao
	readonly pushTokensDao: PushTokensDao
	readonly notificationsDao: NotificationsDao
	readonly keyValueDao: KeyValueDao
}

export async function createDao(db: DB): Promise<AppDAOs> {
	return {
		userDao: new UserDao(db),
		userAuthDao: new UserAuthDao(db),
		tokenDao: new TokenDao(db),
		fileDao: new FileDao(db),
		pushTokensDao: new PushTokensDao(db),
		notificationsDao: new NotificationsDao(db),
		keyValueDao: new KeyValueDao(db),
	}
}
```
