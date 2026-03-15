# Backend Core Framework Templates

These files form the framework. Copy them verbatim — they rarely change between projects.

## `src/core/ResponseCode.ts`
```typescript
export enum ResponseCode {
	ok = 'ok',
	alreadyExists = 'already-exists',
	badRequest = 'bad-request',
	conflict = 'conflict',
	forbidden = 'forbidden',
	gone = 'gone',
	internalError = 'internal-error',
	invalidToken = 'invalid-token',
	notFound = 'not-found',
	payloadTooLarge = 'payload-too-large',
	permissionDenied = 'permission-denied',
	preconditionFailed = 'precondition-failed',
	serviceUnavailable = 'service-unavailable',
	timeout = 'timeout',
	tokenExpired = 'token-expired',
	tooManyRequests = 'too-many-requests',
	unauthenticated = 'unauthenticated',
	unknown = 'unknown',
	unprocessable = 'unprocessable',
	unsupportedMediaType = 'unsupported-media-type',
	validationError = 'validation-error',
}

export function httpStatusFromAppErrorCode(code: ResponseCode): number {
	switch (code) {
		case ResponseCode.ok: return 200
		case ResponseCode.alreadyExists: return 409
		case ResponseCode.badRequest: return 400
		case ResponseCode.conflict: return 409
		case ResponseCode.forbidden: return 403
		case ResponseCode.gone: return 410
		case ResponseCode.internalError: return 500
		case ResponseCode.invalidToken: return 401
		case ResponseCode.notFound: return 404
		case ResponseCode.payloadTooLarge: return 413
		case ResponseCode.permissionDenied: return 403
		case ResponseCode.preconditionFailed: return 412
		case ResponseCode.serviceUnavailable: return 503
		case ResponseCode.timeout: return 408
		case ResponseCode.tokenExpired: return 401
		case ResponseCode.tooManyRequests: return 429
		case ResponseCode.unauthenticated: return 401
		case ResponseCode.unknown: return 500
		case ResponseCode.unprocessable: return 422
		case ResponseCode.unsupportedMediaType: return 415
		case ResponseCode.validationError: return 400
		default: return 500
	}
}

export const statusCodeToResponseCode: Record<number, ResponseCode> = {
	200: ResponseCode.ok,
	400: ResponseCode.badRequest,
	401: ResponseCode.unauthenticated,
	403: ResponseCode.permissionDenied,
	404: ResponseCode.notFound,
	408: ResponseCode.timeout,
	409: ResponseCode.alreadyExists,
	410: ResponseCode.gone,
	412: ResponseCode.preconditionFailed,
	413: ResponseCode.payloadTooLarge,
	415: ResponseCode.unsupportedMediaType,
	422: ResponseCode.unprocessable,
	429: ResponseCode.tooManyRequests,
	500: ResponseCode.unknown,
	503: ResponseCode.serviceUnavailable,
}
```

## `src/core/AppError.ts`
```typescript
import { ResponseCode } from './ResponseCode.js'

export class AppError extends Error {
	private _code: ResponseCode
	private _internalMessage?: string

	constructor(code: ResponseCode, message: string, internalMessage?: string) {
		super(message)
		this._code = code
		this._internalMessage = internalMessage
	}

	get code(): ResponseCode { return this._code }
	get internalMessage(): string | undefined { return this._internalMessage }
	get isAppError(): boolean { return true }

	override toString(): string {
		return `${this.code} :: ${this.name} :: ${this._internalMessage || this.message}`
	}

	static badRequest = (message: string, internalMessage?: string) =>
		new AppError(ResponseCode.badRequest, message, internalMessage)
	static notFound = (message: string, internalMessage?: string) =>
		new AppError(ResponseCode.notFound, message, internalMessage)
	static unauthenticated = (message: string, internalMessage?: string) =>
		new AppError(ResponseCode.unauthenticated, message, internalMessage)
	static permissionDenied = (message: string, internalMessage?: string) =>
		new AppError(ResponseCode.permissionDenied, message, internalMessage)
	static alreadyExists = (message: string, internalMessage?: string) =>
		new AppError(ResponseCode.alreadyExists, message, internalMessage)
	static unknown = (message: string, internalMessage?: string) =>
		new AppError(ResponseCode.unknown, message, internalMessage)
	static forbidden = (message: string, internalMessage?: string) =>
		new AppError(ResponseCode.forbidden, message, internalMessage)
	static invalidToken = (message: string, internalMessage?: string) =>
		new AppError(ResponseCode.invalidToken, message, internalMessage)
	static internalError = (message: string, internalMessage?: string) =>
		new AppError(ResponseCode.internalError, message, internalMessage)
}
```

## `src/core/Result.ts`
```typescript
import { httpStatusFromAppErrorCode, ResponseCode } from './ResponseCode.js'

export interface PaginationData {
	totalRecords: number
	currentPage: number
	totalPages: number
	nextPage?: number | null
	prevPage?: number | null
}

export interface ResultOkOptions {
	internalMessage?: string
	responseType?: 'json' | 'text'
	pagination?: PaginationData
}

export interface ResultErrorOptions<T = any> {
	data?: T
	internalMessage?: string
	responseType?: 'json' | 'text'
}

export class Result<T = any> {
	private constructor(
		public readonly code: ResponseCode,
		public readonly responseType: 'json' | 'text',
		public readonly message: string,
		public readonly data?: T,
		public readonly internalMessage?: string,
		public readonly pagination?: PaginationData,
	) {}

	static ok<T>(message: string, data?: T, args?: ResultOkOptions): Result<T> {
		return new Result<T>(ResponseCode.ok, args?.responseType ?? 'json', message, data, args?.internalMessage, args?.pagination)
	}

	static fail<T>(message: string, args?: ResultErrorOptions<T> & { code?: ResponseCode }): Result<T> {
		return new Result<T>(args?.code ?? ResponseCode.badRequest, args?.responseType ?? 'json', message, args?.data, args?.internalMessage)
	}

	private static createError<T>(code: ResponseCode, message: string, args?: ResultErrorOptions<T>): Result<T> {
		return new Result<T>(code, args?.responseType ?? 'json', message, args?.data, args?.internalMessage)
	}

	static badRequest<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.badRequest, message, args) }
	static notFound<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.notFound, message, args) }
	static unauthenticated<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.unauthenticated, message, args) }
	static permissionDenied<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.permissionDenied, message, args) }
	static alreadyExists<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.alreadyExists, message, args) }
	static unknown<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.unknown, message, args) }
	static conflict<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.conflict, message, args) }
	static forbidden<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.forbidden, message, args) }
	static internalError<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.internalError, message, args) }
	static unprocessable<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.unprocessable, message, args) }
	static invalidToken<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.invalidToken, message, args) }
	static tokenExpired<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.tokenExpired, message, args) }
	static tooManyRequests<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.tooManyRequests, message, args) }
	static gone<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.gone, message, args) }
	static payloadTooLarge<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.payloadTooLarge, message, args) }
	static serviceUnavailable<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.serviceUnavailable, message, args) }
	static timeout<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.timeout, message, args) }
	static validationError<T>(message: string, args?: ResultErrorOptions<T>): Result<T> { return Result.createError(ResponseCode.validationError, message, args) }

	get success(): boolean { return this.code === ResponseCode.ok }
	get value(): T | undefined { return this.data }
	get statusCode(): number { return httpStatusFromAppErrorCode(this.code) }

	json(): any {
		if (this.code === ResponseCode.ok) {
			return { code: this.code, message: this.message, data: this.data, pagination: this.pagination }
		}
		return { code: this.code, message: this.message, error: this.data }
	}
	text(): string { return this.message }
}
```

## `src/core/UseCase.ts`
```typescript
import { RequestContext } from './RequestContext'
import { Result } from './Result'

export abstract class UseCase<TRequest = unknown, TResponse = unknown> {
	constructor(protected readonly request: TRequest) {}
	abstract execute(context: RequestContext): Promise<Result<TResponse>>
}
```

## `src/core/UseCaseRaw.ts`
```typescript
import { HonoRequest } from 'hono'
import { RequestContext } from './RequestContext'
import { Result } from './Result'

export abstract class UseCaseRaw<TResponse = unknown> {
	constructor(protected readonly request: HonoRequest) {}
	abstract execute(context: RequestContext): Promise<Result<TResponse>>
}
```

## `src/core/RequestContext.ts`
```typescript
import { ulid } from 'ulid'
import { Logger } from 'winston'
import { AppDAOs } from '../db/dao-factory'
import { AppServices } from '../services/service-factory'

export interface RequestMetadata {
	readonly sessionId?: string
	readonly userId?: string
}

export interface HttpInfo {
	origin: string
	subdomain: string
	method: string
	path: string
}

export class RequestContext {
	private _type: 'http' | 'pubsub' | 'worker-queue' | 'rpc'
	private _logger: Logger
	private _requestId: string
	private _startTime: number
	private _metadata: RequestMetadata
	private _appDAOs: AppDAOs
	private _appServices: AppServices
	private _httpInfo?: HttpInfo
	private _extra: Record<string, any>
	private _traceHeaders: Record<string, string>

	constructor(args: {
		type: 'http' | 'pubsub' | 'worker-queue' | 'rpc'
		requestId?: string
		appDAOs: AppDAOs
		appServices: AppServices
		logger: Logger
		httpInfo?: HttpInfo
		extra?: Record<string, any>
		metadata?: RequestMetadata
		traceHeaders?: Record<string, string>
	}) {
		this._requestId = args.requestId ?? ulid()
		this._startTime = Date.now()
		this._appDAOs = args.appDAOs
		this._appServices = args.appServices
		this._logger = args.logger
		this._httpInfo = args.httpInfo
		this._extra = args.extra ?? {}
		this._metadata = args.metadata ?? {}
		this._type = args.type
		this._traceHeaders = args.traceHeaders ?? {}
	}

	get appDAOs(): AppDAOs { return this._appDAOs }
	get appServices(): AppServices { return this._appServices }
	get logger(): Logger { return this._logger }
	get requestId(): string { return this._requestId }
	get type(): 'http' | 'pubsub' | 'worker-queue' | 'rpc' { return this._type }
	get metadata(): RequestMetadata { return this._metadata }
	get isAuthenticated(): boolean { return this._metadata.userId !== undefined }
	get startTime(): number { return this._startTime }
	get elapsedTime(): number { return Date.now() - this._startTime }
	get httpInfo(): HttpInfo | undefined { return this._httpInfo }
	get extra(): Record<string, any> { return this._extra }
	get traceHeaders(): Record<string, string> { return this._traceHeaders }

	setMetadata(metadata: RequestMetadata): void { this._metadata = metadata }
}
```

## `src/core/RouteHandler.ts`
```typescript
import { Context, HonoRequest } from 'hono'
import { ContentfulStatusCode } from 'hono/utils/http-status'
import { ZodError, z } from 'zod'
import { AppError } from './AppError.js'
import { RequestContext } from './RequestContext.js'
import { ResponseCode, httpStatusFromAppErrorCode, statusCodeToResponseCode } from './ResponseCode.js'
import { UseCase } from './UseCase.js'
import { UseCaseRaw } from './UseCaseRaw.js'

function handleRouteError(error: unknown, requestContext: RequestContext, c: Context) {
	let displayError: string
	let code: ContentfulStatusCode = 500

	if (error instanceof AppError) {
		code = (httpStatusFromAppErrorCode(error.code) ?? 500) as ContentfulStatusCode
		displayError = error.message
		requestContext.logger.error('Route handler error (AppError)', {
			code: error.code, message: error.message, internalMessage: error.internalMessage, stack: error.stack, elapsedTime: requestContext.elapsedTime,
		})
	} else {
		displayError = 'Internal server error'
		const errorMessage = error instanceof Error ? error.message : 'Unknown error'
		const errorStack = error instanceof Error ? error.stack : undefined
		requestContext.logger.error('Route handler error (Unexpected)', { error: errorMessage, stack: errorStack, elapsedTime: requestContext.elapsedTime })
	}

	return c.json({ code: statusCodeToResponseCode[code] ?? ResponseCode.unknown, message: displayError }, code)
}

export function createRouteHandler<TRequest = unknown, TResponse = unknown>(
	UseCaseClass: new (request: TRequest) => UseCase<TRequest, TResponse>,
	requestSchema?: z.ZodSchema<TRequest>,
) {
	return async (c: Context) => {
		const requestContext = c.get('requestContext') as RequestContext
		try {
			requestContext.logger.info('Route handler started')
			let request: TRequest

			if (requestSchema) {
				const rawRequest = await extractRequest(c)
				const validationResult = requestSchema.safeParse(rawRequest)
				if (!validationResult.success) {
					requestContext.logger.warn('Request validation failed', { errors: validationResult.error, request: rawRequest })
					return c.json({ code: ResponseCode.badRequest, message: formattedErrors(validationResult.error) }, 400)
				}
				request = validationResult.data
			} else {
				request = await extractRequest(c)
			}

			const useCase = new UseCaseClass(request)
			const response = await useCase.execute(requestContext)
			requestContext.logger.info('Route handler completed', { elapsedTime: requestContext.elapsedTime })
			return response.responseType === 'json'
				? c.json(response.json(), response.statusCode as ContentfulStatusCode)
				: c.text(response.text(), response.statusCode as ContentfulStatusCode)
		} catch (error) {
			return handleRouteError(error, requestContext, c)
		}
	}
}

export function createRawRouteHandler<TResponse = unknown>(
	UseCaseClass: new (request: HonoRequest) => UseCaseRaw<TResponse>,
) {
	return async (c: Context) => {
		const requestContext = c.get('requestContext') as RequestContext
		try {
			requestContext.logger.info('Route handler started')
			const useCase = new UseCaseClass(c.req)
			const response = await useCase.execute(requestContext)
			requestContext.logger.info('Route handler completed', { elapsedTime: requestContext.elapsedTime })
			return response.responseType === 'json'
				? c.json(response.json(), response.statusCode as ContentfulStatusCode)
				: c.text(response.text(), response.statusCode as ContentfulStatusCode)
		} catch (error) {
			return handleRouteError(error, requestContext, c)
		}
	}
}

async function extractRequest(c: Context): Promise<any> {
	const method = c.req.method.toLowerCase()
	const query = c.req.query()
	const params = c.req.param()
	let body = {}
	if (method === 'post' || method === 'put' || method === 'patch') {
		try { body = await c.req.json() } catch { }
	}
	return { ...query, ...params, ...body }
}

function formattedErrors(error: ZodError) {
	return error.issues.map((issue) => `• ${issue.path.join('.') || 'Input'}: ${issue.message}`).join('\n')
}
```

## `src/core/RouteRegisterer.ts`
```typescript
import { Hono, HonoRequest, MiddlewareHandler } from 'hono'
import { describeRoute } from 'hono-openapi'
import { z } from 'zod'
import { createRawRouteHandler, createRouteHandler } from './RouteHandler'
import { UseCase } from './UseCase'
import { UseCaseRaw } from './UseCaseRaw'

export class RouteRegisterer {
	private hono: Hono
	private prefix: string
	private tag: string

	constructor(args: { prefix?: string; tag?: string; router?: Hono }) {
		this.hono = args.router ?? new Hono()
		this.prefix = args.prefix ?? ''
		this.tag = args.tag ?? ''
	}

	register<TRequest = unknown, TResponse = unknown>(
		route: string,
		args: {
			openapi?: { tags?: string[]; summary?: string; description?: string; hide?: boolean }
			useCase: new (request: TRequest) => UseCase<TRequest, TResponse>
			requestSchema?: z.ZodSchema<TRequest>
		},
	) {
		const { useCase, requestSchema, openapi } = args
		let middleware: MiddlewareHandler | undefined
		if (openapi || this.tag) {
			const tags: string[] = [...(openapi?.tags ?? []), ...(this.tag ? [this.tag] : [])]
			if (tags.length > 0 || openapi?.summary || openapi?.description) {
				middleware = describeRoute({ tags, summary: openapi?.summary, description: openapi?.description, hide: openapi?.hide })
			}
		}
		if (middleware) {
			this.hono.post(this.prefix + route, middleware, createRouteHandler(useCase, requestSchema))
		} else {
			this.hono.post(this.prefix + route, createRouteHandler(useCase, requestSchema))
		}
	}

	registerRaw<TResponse = unknown>(
		route: string,
		args: {
			openapi?: { tags?: string[]; summary?: string; description?: string; hide?: boolean }
			useCase: new (request: HonoRequest) => UseCaseRaw<TResponse>
		},
	) {
		const { useCase, openapi } = args
		let middleware: MiddlewareHandler | undefined
		if (openapi || this.tag) {
			const tags: string[] = [...(openapi?.tags ?? []), ...(this.tag ? [this.tag] : [])]
			if (tags.length > 0 || openapi?.summary || openapi?.description) {
				middleware = describeRoute({ tags, summary: openapi?.summary, description: openapi?.description, hide: openapi?.hide })
			}
		}
		if (middleware) {
			this.hono.post(this.prefix + route, middleware, createRawRouteHandler(useCase))
		} else {
			this.hono.post(this.prefix + route, createRawRouteHandler(useCase))
		}
	}

	router(): Hono { return this.hono }
}
```

## `src/core/Tracer.ts`
```typescript
export interface Tracer {
	captureTraceContext(): Record<string, string>
	backgroundTransaction<T>(name: string, group: string, traceContext: Record<string, string> | undefined, fn: () => Promise<T>): Promise<T>
	setAttributes(attrs: Record<string, string | number | boolean>): void
	noticeError(error: Error): void
}

class NoopTracer implements Tracer {
	captureTraceContext(): Record<string, string> { return {} }
	async backgroundTransaction<T>(_n: string, _g: string, _t: Record<string, string> | undefined, fn: () => Promise<T>): Promise<T> { return fn() }
	setAttributes(_attrs: Record<string, string | number | boolean>): void {}
	noticeError(_error: Error): void {}
}

let _tracer: Tracer = new NoopTracer()
let _initialized = false

export function getTracer(): Tracer { return _tracer }
export function setTracer(tracer: Tracer): void {
	if (_initialized) throw new Error('Tracer already initialized.')
	_tracer = tracer
	_initialized = true
}
```

## `src/core/TracedJob.ts`
```typescript
import type { Job, JobsOptions, Queue, WorkerOptions } from 'bullmq'
import { Worker } from 'bullmq'
import { logger } from '../logger'
import type { RequestContext } from './RequestContext'
import { getTracer } from './Tracer'

export interface JobEnvelope<T> {
	payload: T
	_trace?: { originRequestId?: string; headers: Record<string, string> }
}

function unwrapEnvelope<T>(data: JobEnvelope<T> | T): { payload: T; originRequestId?: string; headers?: Record<string, string> } {
	if (data && typeof data === 'object' && 'payload' in data && '_trace' in data) {
		const envelope = data as JobEnvelope<T>
		return { payload: envelope.payload, originRequestId: envelope._trace?.originRequestId, headers: envelope._trace?.headers }
	}
	return { payload: data as T }
}

export async function enqueueJob<T>(
	context: RequestContext,
	params: { queue: Queue<JobEnvelope<T>>; name: string; payload: T; opts?: JobsOptions },
): Promise<string> {
	const { queue, name, payload, opts } = params
	const envelope: JobEnvelope<T> = {
		payload,
		_trace: { originRequestId: context.requestId, headers: context.traceHeaders },
	}
	const job = await queue.add(name, envelope, opts)
	return job.id!
}

export function createTracedWorker<TData, TReturn>(
	queueName: string,
	processor: (data: TData, job: Job<JobEnvelope<TData>, TReturn>, originRequestId?: string) => Promise<TReturn>,
	opts: WorkerOptions,
): Worker<JobEnvelope<TData>, TReturn> {
	const worker = new Worker<JobEnvelope<TData>, TReturn>(
		queueName,
		async (job) => {
			const { payload, originRequestId, headers } = unwrapEnvelope(job.data)
			return getTracer().backgroundTransaction(queueName, 'BullMQ', headers, async () => {
				getTracer().setAttributes({ 'job.id': job.id ?? '', 'job.queue': queueName, ...(originRequestId ? { 'origin.requestId': originRequestId } : {}) })
				return processor(payload, job, originRequestId)
			})
		},
		opts,
	)
	worker.on('failed', (job, error) => {
		getTracer().noticeError(error)
		logger.error('job failed', { jobId: job?.id, queue: queueName, error })
	})
	return worker
}
```

## `src/core/core.ts`
```typescript
export { AppError } from './AppError'
export { Result } from './Result'
export { ResponseCode, httpStatusFromAppErrorCode } from './ResponseCode'
export { UseCase } from './UseCase'
export { UseCaseRaw } from './UseCaseRaw'
export { RequestContext } from './RequestContext'
export { createRouteHandler, createRawRouteHandler } from './RouteHandler'
export { RouteRegisterer } from './RouteRegisterer'
export { getTracer, setTracer } from './Tracer'
export { enqueueJob, createTracedWorker } from './TracedJob'
export type { JobEnvelope } from './TracedJob'
```

## `src/core/mcp/MCPServer.ts`
```typescript
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js'
import { StreamableHTTPServerTransport } from '@modelcontextprotocol/sdk/server/streamableHttp.js'
import { Hono } from 'hono'
import { ToolBase } from './ToolBase'

export class MCPServer {
	private server: McpServer
	private tools: ToolBase[] = []

	constructor(args: { name: string; version: string; title: string }) {
		this.server = new McpServer({ name: args.name, version: args.version })
	}

	addTool(tool: ToolBase): this {
		this.tools.push(tool)
		return this
	}

	addToolClass(ToolClass: new () => ToolBase): this {
		this.tools.push(new ToolClass())
		return this
	}

	startHttpTransport() {
		for (const tool of this.tools) {
			tool.register(this.server)
		}

		return async (c: any) => {
			const transport = new StreamableHTTPServerTransport({ sessionIdGenerator: undefined })
			await this.server.connect(transport)
			const req = c.req.raw
			const res = await transport.handleRequest(req)
			return res
		}
	}
}
```

## `src/core/mcp/ToolBase.ts`
```typescript
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js'
import { z } from 'zod'

export abstract class ToolBase {
	abstract register(server: McpServer): void
}
```

## `src/logger.ts`
```typescript
import { createLogger, format, Logger, transports } from 'winston'

export type ChildLogger = Logger

const isProd = process.env.NODE_ENV === 'production'
const level = process.env.LOG_LEVEL || 'debug'

const { combine, timestamp, colorize, printf, errors, splat, json } = format

const devFormat = combine(
	colorize(),
	timestamp({ format: 'YYYY-MM-DD HH:mm:ss' }),
	errors({ stack: true }),
	splat(),
	printf(({ timestamp, level, message, stack, ...meta }) => {
		let line = `[${timestamp}] ${level}: ${message}`
		if (stack) line += `\n${stack}`
		if (Object.keys(meta).length) line += `\n${JSON.stringify(meta, null, 2)}`
		return line
	}),
)

const prodFormat = combine(timestamp(), errors({ stack: true }), splat(), json())

export const logger = createLogger({
	level,
	format: isProd ? prodFormat : devFormat,
	transports: [new transports.Console({ handleExceptions: true })],
})
```

## `src/app.ts`
```typescript
import { serveStatic } from '@hono/node-server/serve-static'
import { Hono } from 'hono'
import { cors } from 'hono/cors'
import { showRoutes } from 'hono/dev'
import { redisClient } from './clients/redis-client'
import { config } from './config/config'
import { dbManager } from './db/db'
import { exampleMcpServer } from './mcp/math-example/mcp-server-example'
import { createRequestContextMiddleware } from './middlewares/create-request-context'
import { registerBullMqUI } from './mq/create-board'
import { initScheduledNotificationsCron } from './mq/queues/scheduled-notifications/scheduled-notifications-queue'
import { startWorkers } from './mq/workers/worker'
import { createOpenApiSpecs } from './utils/swagger-utils'
import { routerV1 } from './use-cases/router-v1'

export async function createApp(): Promise<Hono> {
	const db = await dbManager.connect(config.db.connectionString)
	const app = new Hono()

	app.use('*', cors({ origin: '*' }))
	app.use('/assets/*', serveStatic({ root: './out/frontend' }))
	app.use('/favicon.png', serveStatic({ path: './out/frontend/favicon.png' }))

	app.use(createRequestContextMiddleware({ db, redisClient }))
	registerBullMqUI(app, '/bull-board')

	app.route('/api/v1', routerV1)

	app.all(config.mcp.exampleServerPath, exampleMcpServer.startHttpTransport())

	createOpenApiSpecs(app)

	// Serve React frontend for all unmatched routes
	app.use('*', serveStatic({ path: './out/frontend/index.html' }))

	showRoutes(app)

	setTimeout(async () => {
		await startWorkers()
		await initScheduledNotificationsCron()
	}, 3000)

	return app
}
```

## `src/main.ts`
```typescript
import { serve } from '@hono/node-server'
import { createApp } from './app'
import { config } from './config/config'
import { logger } from './logger'

async function start() {
	const app = await createApp()
	serve(
		{ fetch: app.fetch, port: config.server.port },
		() => { logger.info(`Server running on http://localhost:${config.server.port}`) },
	)
}

start()
```

## `src/mcp/math-example/tools/AddNumbersTool.ts`
```typescript
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js'
import { z } from 'zod'
import { ToolBase } from '../../../core/mcp/ToolBase'

export class AddNumbersTool extends ToolBase {
	register(server: McpServer): void {
		server.tool('add', { a: z.number(), b: z.number() }, async ({ a, b }) => ({
			content: [{ type: 'text', text: `${a} + ${b} = ${a + b}` }],
		}))
	}
}
```

## `src/mcp/math-example/tools/GreetingTool.ts`
```typescript
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js'
import { z } from 'zod'
import { ToolBase } from '../../../core/mcp/ToolBase'

export class GreetingTool extends ToolBase {
	register(server: McpServer): void {
		server.tool('greet', { name: z.string() }, async ({ name }) => ({
			content: [{ type: 'text', text: `Hello, ${name}! Welcome to the MCP server.` }],
		}))
	}
}
```

## `src/mcp/math-example/mcp-server-example.ts`
```typescript
import { MCPServer } from '../../core/mcp/MCPServer'
import { AddNumbersTool } from './tools/AddNumbersTool'
import { GreetingTool } from './tools/GreetingTool'

export const exampleMcpServer = new MCPServer({
	name: 'example-mcp-server',
	version: '1.0.0',
	title: 'Example MCP Server',
})
	.addToolClass(AddNumbersTool)
	.addTool(new GreetingTool())
```
