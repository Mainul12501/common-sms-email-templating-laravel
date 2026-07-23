 Plan to implement                                                                                                    │
│                                                                                                                      │
│ Notification Module Plan — SMS, Email & Push Notification Templating System                                          │
│                                                                                                                      │
│ Context                                                                                                              │
│                                                                                                                      │
│ Building a reusable Notification module using nwidart/laravel-modules (v13) for a Laravel 12 ecommerce app. The      │
│ module provides a unified templating system for SMS, Email, and Push Notifications with dynamic template creation,   │
│ Blade-syntax placeholders, full send logging, and queue support.                                                     │
│                                                                                                                      │
│ Stack decisions:                                                                                                     │
│ - SMS: xenon/laravelbdsms (multi-vendor BD SMS)                                                                      │
│ - Push: Firebase Cloud Messaging (FCM)                                                                               │
│ - UI: Blade + Yajra DataTables                                                                                       │
│ - Placeholders: Blade syntax ({{ $user_name }}, {{ $order_id }})                                                     │
│ - Logging: Full audit log of every notification sent                                                                 │
│ - Queue: All notifications queueable                                                                                 │
│                                                                                                                      │
│ ---                                                                                                                  │
│ Database Design                                                                                                      │
│                                                                                                                      │
│ Table: notification_templates                                                                                        │
│                                                                                                                      │
│ The single source of truth for all templates (SMS, Email, Push).                                                     │
│                                                                                                                      │
│ Column: id                                                                                                           │
│ Type: bigint PK                                                                                                      │
│ Description: Auto increment                                                                                          │
│ ────────────────────────────────────────                                                                             │
│ Column: name                                                                                                         │
│ Type: string                                                                                                         │
│ Description: Human-readable name (e.g. "Order Confirmation Email")                                                   │
│ ────────────────────────────────────────                                                                             │
│ Column: slug                                                                                                         │
│ Type: string unique                                                                                                  │
│ Description: Machine key (e.g. order_confirmation_email) — used to reference template in code                        │
│ ────────────────────────────────────────                                                                             │
│ Column: channel                                                                                                      │
│ Type: enum                                                                                                           │
│ Description: email, sms, push                                                                                        │
│ ────────────────────────────────────────                                                                             │
│ Column: subject                                                                                                      │
│ Type: string nullable                                                                                                │
│ Description: Email subject line (Blade syntax). Null for SMS/Push                                                    │
│ ────────────────────────────────────────                                                                             │
│ Column: body                                                                                                         │
│ Type: text                                                                                                           │
│ Description: Template body with Blade syntax placeholders                                                            │
│ ────────────────────────────────────────                                                                             │
│ Column: push_title                                                                                                   │
│ Type: string nullable                                                                                                │
│ Description: Push notification title (for push channel only)                                                         │
│ ────────────────────────────────────────                                                                             │
│ Column: push_image                                                                                                   │
│ Type: string nullable                                                                                                │
│ Description: Optional image URL for push                                                                             │
│ ────────────────────────────────────────                                                                             │
│ Column: variables                                                                                                    │
│ Type: json                                                                                                           │
│ Description: List of available placeholder variable names, e.g. ["user_name", "order_id", "amount"]                  │
│ ────────────────────────────────────────                                                                             │
│ Column: is_active                                                                                                    │
│ Type: boolean default true                                                                                           │
│ Description: Enable/disable template                                                                                 │
│ ────────────────────────────────────────                                                                             │
│ Column: metadata                                                                                                     │
│ Type: json nullable                                                                                                  │
│ Description: Extra config (email from/reply-to overrides, SMS sender ID, FCM topic, etc.)                            │
│ ────────────────────────────────────────                                                                             │
│ Column: created_by                                                                                                   │
│ Type: bigint FK nullable                                                                                             │
│ Description: User who created                                                                                        │
│ ────────────────────────────────────────                                                                             │
│ Column: updated_by                                                                                                   │
│ Type: bigint FK nullable                                                                                             │
│ Description: User who last updated                                                                                   │
│ ────────────────────────────────────────                                                                             │
│ Column: created_at                                                                                                   │
│ Type: timestamp                                                                                                      │
│ Description:                                                                                                         │
│ ────────────────────────────────────────                                                                             │
│ Column: updated_at                                                                                                   │
│ Type: timestamp                                                                                                      │
│ Description:                                                                                                         │
│ ────────────────────────────────────────                                                                             │
│ Column: deleted_at                                                                                                   │
│ Type: timestamp nullable                                                                                             │
│ Description: Soft delete                                                                                             │
│                                                                                                                      │
│ Indexes: slug (unique), channel, is_active                                                                           │
│                                                                                                                      │
│ Table: notification_template_assignments                                                                             │
│                                                                                                                      │
│ Maps a template to a notification event so modules can look up which template to use without hardcoding.             │
│                                                                                                                      │
│ Column: id                                                                                                           │
│ Type: bigint PK                                                                                                      │
│ Description:                                                                                                         │
│ ────────────────────────────────────────                                                                             │
│ Column: event_key                                                                                                    │
│ Type: string                                                                                                         │
│ Description: Business event identifier (e.g. order.placed, user.registered, payment.success)                         │
│ ────────────────────────────────────────                                                                             │
│ Column: channel                                                                                                      │
│ Type: enum                                                                                                           │
│ Description: email, sms, push                                                                                        │
│ ────────────────────────────────────────                                                                             │
│ Column: notification_template_id                                                                                     │
│ Type: bigint FK                                                                                                      │
│ Description: Links to notification_templates.id                                                                      │
│ ────────────────────────────────────────                                                                             │
│ Column: is_active                                                                                                    │
│ Type: boolean default true                                                                                           │
│ Description: Can disable an assignment without deleting                                                              │
│ ────────────────────────────────────────                                                                             │
│ Column: created_at                                                                                                   │
│ Type: timestamp                                                                                                      │
│ Description:                                                                                                         │
│ ────────────────────────────────────────                                                                             │
│ Column: updated_at                                                                                                   │
│ Type: timestamp                                                                                                      │
│ Description:                                                                                                         │
│                                                                                                                      │
│ Unique constraint: (event_key, channel) — one template per event per channel.                                        │
│ Index: event_key                                                                                                     │
│                                                                                                                      │
│ This table is the key to avoiding hardcode. Other modules just fire an event key like order.placed, and this table   │
│ resolves which template to use for each channel.                                                                     │
│                                                                                                                      │
│ Table: notification_logs                                                                                             │
│                                                                                                                      │
│ Audit trail of every notification sent.                                                                              │
│                                                                                                                      │
│ ┌──────────────────────────┬────────────────────┬─────────────────────────────────────────────────────────────┐      │
│ │          Column          │        Type        │                         Description                         │      │
│ ├──────────────────────────┼────────────────────┼─────────────────────────────────────────────────────────────┤      │
│ │ id                       │ bigint PK          │                                                             │      │
│ ├──────────────────────────┼────────────────────┼─────────────────────────────────────────────────────────────┤      │
│ │ notification_template_id │ bigint FK nullable │ Template used (nullable in case of ad-hoc sends)            │      │
│ ├──────────────────────────┼────────────────────┼─────────────────────────────────────────────────────────────┤      │
│ │ channel                  │ enum               │ email, sms, push                                            │      │
│ ├──────────────────────────┼────────────────────┼─────────────────────────────────────────────────────────────┤      │
│ │ notifiable_type          │ string             │ Polymorphic — model class (e.g. App\Models\User)            │      │
│ ├──────────────────────────┼────────────────────┼─────────────────────────────────────────────────────────────┤      │
│ │ notifiable_id            │ bigint             │ Polymorphic — model ID                                      │      │
│ ├──────────────────────────┼────────────────────┼─────────────────────────────────────────────────────────────┤      │
│ │ recipient                │ string             │ Actual recipient (email address / phone number / FCM token) │      │
│ ├──────────────────────────┼────────────────────┼─────────────────────────────────────────────────────────────┤      │
│ │ subject                  │ string nullable    │ Rendered subject                                            │      │
│ ├──────────────────────────┼────────────────────┼─────────────────────────────────────────────────────────────┤      │
│ │ body                     │ text               │ Rendered body content                                       │      │
│ ├──────────────────────────┼────────────────────┼─────────────────────────────────────────────────────────────┤      │
│ │ variables_used           │ json nullable      │ The actual variable values used for rendering               │      │
│ ├──────────────────────────┼────────────────────┼─────────────────────────────────────────────────────────────┤      │
│ │ status                   │ enum               │ queued, sent, failed                                        │      │
│ ├──────────────────────────┼────────────────────┼─────────────────────────────────────────────────────────────┤      │
│ │ failure_reason           │ text nullable      │ Error message if failed                                     │      │
│ ├──────────────────────────┼────────────────────┼─────────────────────────────────────────────────────────────┤      │
│ │ sent_at                  │ timestamp nullable │ When actually sent                                          │      │
│ ├──────────────────────────┼────────────────────┼─────────────────────────────────────────────────────────────┤      │
│ │ created_at               │ timestamp          │                                                             │      │
│ └──────────────────────────┴────────────────────┴─────────────────────────────────────────────────────────────┘      │
│                                                                                                                      │
│ Indexes: notifiable_type + notifiable_id (polymorphic), channel, status, notification_template_id                    │
│                                                                                                                      │
│ ---                                                                                                                  │
│ Module Structure                                                                                                     │
│                                                                                                                      │
│ Modules/                                                                                                             │
│ └── Notification/                                                                                                    │
│     ├── app/                                                                                                         │
│     │   ├── Http/                                                                                                    │
│     │   │   ├── Controllers/                                                                                         │
│     │   │   │   └── NotificationTemplateController.php    # CRUD for templates                                       │
│     │   │   │   └── NotificationAssignmentController.php  # CRUD for assignments                                     │
│     │   │   │   └── NotificationLogController.php         # View logs                                                │
│     │   │   └── Requests/                                                                                            │
│     │   │       └── StoreTemplateRequest.php                                                                         │
│     │   │       └── UpdateTemplateRequest.php                                                                        │
│     │   │       └── StoreAssignmentRequest.php                                                                       │
│     │   ├── Models/                                                                                                  │
│     │   │   ├── NotificationTemplate.php                                                                             │
│     │   │   ├── NotificationTemplateAssignment.php                                                                   │
│     │   │   └── NotificationLog.php                                                                                  │
│     │   ├── Services/                                                                                                │
│     │   │   ├── TemplateRenderService.php        # Compiles Blade templates with variables                           │
│     │   │   ├── NotificationDispatchService.php  # Main dispatcher — resolves template, renders, sends               │
│     │   │   ├── Channels/                                                                                            │
│     │   │   │   ├── EmailChannel.php             # Sends via Laravel Mail                                            │
│     │   │   │   ├── SmsChannel.php               # Sends via xenon/laravelbdsms                                      │
│     │   │   │   └── PushChannel.php              # Sends via FCM                                                     │
│     │   │   └── NotificationLogService.php       # Logs sent/failed notifications                                    │
│     │   └── Providers/                                                                                               │
│     │       └── NotificationServiceProvider.php  # Binds services, registers routes                                  │
│     ├── config/                                                                                                      │
│     │   └── config.php                           # Module config (FCM credentials, defaults)                         │
│     ├── database/                                                                                                    │
│     │   ├── migrations/                                                                                              │
│     │   │   ├── create_notification_templates_table.php                                                              │
│     │   │   ├── create_notification_template_assignments_table.php                                                   │
│     │   │   └── create_notification_logs_table.php                                                                   │
│     │   └── seeders/                                                                                                 │
│     │       └── NotificationDatabaseSeeder.php                                                                       │
│     ├── resources/                                                                                                   │
│     │   └── views/                                                                                                   │
│     │       └── templates/                                                                                           │
│     │       │   ├── index.blade.php              # DataTable listing                                                 │
│     │       │   ├── create.blade.php             # Create form                                                       │
│     │       │   ├── edit.blade.php               # Edit form                                                         │
│     │       │   └── show.blade.php               # Preview rendered template                                         │
│     │       └── assignments/                                                                                         │
│     │       │   ├── index.blade.php                                                                                  │
│     │       │   └── create-edit.blade.php                                                                            │
│     │       └── logs/                                                                                                │
│     │           └── index.blade.php              # DataTable of sent notifications                                   │
│     ├── routes/                                                                                                      │
│     │   └── web.php                              # Admin routes for template management                              │
│     └── composer.json                                                                                                │
│                                                                                                                      │
│ ---                                                                                                                  │
│ Key Files & Their Responsibilities                                                                                   │
│                                                                                                                      │
│ 1. Models                                                                                                            │
│                                                                                                                      │
│ NotificationTemplate                                                                                                 │
│ - Fillable: name, slug, channel, subject, body, push_title, push_image, variables (cast as array), is_active,        │
│ metadata (cast as array), created_by, updated_by                                                                     │
│ - SoftDeletes                                                                                                        │
│ - Relationships: assignments(), logs(), creator(), updater()                                                         │
│ - Scope: scopeActive(), scopeByChannel()                                                                             │
│                                                                                                                      │
│ NotificationTemplateAssignment                                                                                       │
│ - Fillable: event_key, channel, notification_template_id, is_active                                                  │
│ - Relationships: template()                                                                                          │
│ - Scope: scopeForEvent($eventKey, $channel)                                                                          │
│                                                                                                                      │
│ NotificationLog                                                                                                      │
│ - Fillable: all columns                                                                                              │
│ - Relationships: template(), notifiable() (morphTo)                                                                  │
│ - Casts: variables_used as array                                                                                     │
│                                                                                                                      │
│ 2. Services                                                                                                          │
│                                                                                                                      │
│ TemplateRenderService                                                                                                │
│ render(string $bladeString, array $variables): string                                                                │
│ - Takes raw Blade template string + variables array                                                                  │
│ - Uses Blade::compileString() + eval or Blade::render() (Laravel 12 supports inline Blade rendering)                 │
│ - Returns compiled HTML/text                                                                                         │
│                                                                                                                      │
│ NotificationDispatchService — The main entry point other modules call                                                │
│ // Send by event key (dynamic assignment lookup)                                                                     │
│ sendByEvent(string $eventKey, Model $notifiable, array $variables, array $channels = []): void                       │
│                                                                                                                      │
│ // Send using a specific template slug directly                                                                      │
│ sendByTemplate(string $templateSlug, Model $notifiable, array $variables): void                                      │
│ - Looks up assignment for the event+channel                                                                          │
│ - Loads template                                                                                                     │
│ - Renders via TemplateRenderService                                                                                  │
│ - Dispatches to appropriate Channel class                                                                            │
│ - Logs via NotificationLogService                                                                                    │
│ - All dispatches are queued via Laravel Jobs                                                                         │
│                                                                                                                      │
│ EmailChannel                                                                                                         │
│ - Uses Laravel's Mail::raw() or a Mailable with rendered content                                                     │
│ - Reads recipient from $notifiable->email                                                                            │
│                                                                                                                      │
│ SmsChannel                                                                                                           │
│ - Uses xenon/laravelbdsms API: LaravelBDSms::send($to, $message)                                                     │
│ - Reads recipient from $notifiable->phone (you may need to add a phone column to users)                              │
│                                                                                                                      │
│ PushChannel                                                                                                          │
│ - Uses FCM HTTP v1 API via a simple HTTP client call or a package like laravel-notification-channels/fcm             │
│ - Reads FCM token from $notifiable->fcm_token (needs column on users)                                                │
│                                                                                                                      │
│ NotificationLogService                                                                                               │
│ log(array $data): NotificationLog                                                                                    │
│ markSent(NotificationLog $log): void                                                                                 │
│ markFailed(NotificationLog $log, string $reason): void                                                               │
│                                                                                                                      │
│ 3. Controller CRUD (Service Pattern)                                                                                 │
│                                                                                                                      │
│ Each controller delegates to a service. Example flow for NotificationTemplateController:                             │
│                                                                                                                      │
│ index()    → DataTable listing of templates                                                                          │
│ create()   → Show create form                                                                                        │
│ store()    → Validate via FormRequest → Service creates template                                                     │
│ edit($id)  → Show edit form with existing data                                                                       │
│ update($id)→ Validate → Service updates template                                                                     │
│ destroy($id)→ Service soft-deletes                                                                                   │
│ show($id)  → Preview: render template with sample variables                                                          │
│                                                                                                                      │
│ 4. Job (Queue Support)                                                                                               │
│                                                                                                                      │
│ SendNotificationJob (dispatchable, queueable)                                                                        │
│ - Receives: template, notifiable, variables, channel                                                                 │
│ - Renders template                                                                                                   │
│ - Sends via appropriate channel                                                                                      │
│ - Logs result (sent/failed)                                                                                          │
│ - Retry logic with exponential backoff                                                                               │
│                                                                                                                      │
│ ---                                                                                                                  │
│ How Other Modules Use This (No Hardcoding)                                                                           │
│                                                                                                                      │
│ Step 1: Admin creates a template in the UI (e.g., slug: order_placed_email, channel: email)                          │
│                                                                                                                      │
│ Step 2: Admin creates an assignment: event_key = order.placed, channel = email, template = the one above             │
│                                                                                                                      │
│ Step 3: In the Order module, when an order is placed:                                                                │
│                                                                                                                      │
│ use Modules\Notification\app\Services\NotificationDispatchService;                                                   │
│                                                                                                                      │
│ class OrderService                                                                                                   │
│ {                                                                                                                    │
│     public function __construct(private NotificationDispatchService $dispatcher) {}                                  │
│                                                                                                                      │
│     public function placeOrder(User $user, array $data)                                                              │
│     {                                                                                                                │
│         // ... order logic ...                                                                                       │
│                                                                                                                      │
│         // Fire notification — no template hardcoded!                                                                │
│         $this->dispatcher->sendByEvent('order.placed', $user, [                                                      │
│             'user_name' => $user->name,                                                                              │
│             'order_id'  => $order->id,                                                                               │
│             'amount'    => $order->total,                                                                            │
│         ]);                                                                                                          │
│         // This automatically sends on ALL assigned channels (email + sms + push if assigned)                        │
│     }                                                                                                                │
│ }                                                                                                                    │
│                                                                                                                      │
│ The system looks up notification_template_assignments for event_key = 'order.placed', finds all active channel       │
│ assignments, loads each template, renders with the variables, and queues the send.                                   │
│                                                                                                                      │
│ To change the template or disable a channel — just update the assignment in the admin panel. Zero code changes.      │
│                                                                                                                      │
│ ---                                                                                                                  │
│ Implementation Steps                                                                                                 │
│                                                                                                                      │
│ Step 1: Initialize nwidart/laravel-modules                                                                           │
│                                                                                                                      │
│ - Run php artisan vendor:publish for modules config                                                                  │
│ - Run php artisan module:make Notification to scaffold the module                                                    │
│                                                                                                                      │
│ Step 2: Install additional packages                                                                                  │
│                                                                                                                      │
│ - composer require xenon/laravelbdsms (SMS)                                                                          │
│ - composer require kreait/laravel-firebase or use raw FCM HTTP API (Push)                                            │
│                                                                                                                      │
│ Step 3: Create migrations                                                                                            │
│                                                                                                                      │
│ - notification_templates table                                                                                       │
│ - notification_template_assignments table                                                                            │
│ - notification_logs table                                                                                            │
│ - Add phone and fcm_token columns to users table (if not present)                                                    │
│                                                                                                                      │
│ Step 4: Create Models                                                                                                │
│                                                                                                                      │
│ - NotificationTemplate, NotificationTemplateAssignment, NotificationLog                                              │
│ - With relationships, casts, scopes                                                                                  │
│                                                                                                                      │
│ Step 5: Create Services                                                                                              │
│                                                                                                                      │
│ - TemplateRenderService                                                                                              │
│ - NotificationDispatchService                                                                                        │
│ - EmailChannel, SmsChannel, PushChannel                                                                              │
│ - NotificationLogService                                                                                             │
│                                                                                                                      │
│ Step 6: Create the queued Job                                                                                        │
│                                                                                                                      │
│ - SendNotificationJob                                                                                                │
│                                                                                                                      │
│ Step 7: Create Controllers + Form Requests                                                                           │
│                                                                                                                      │
│ - NotificationTemplateController (CRUD)                                                                              │
│ - NotificationAssignmentController (CRUD)                                                                            │
│ - NotificationLogController (read-only listing)                                                                      │
│ - Validation requests                                                                                                │
│                                                                                                                      │
│ Step 8: Create Routes                                                                                                │
│                                                                                                                      │
│ - Admin routes under /admin/notifications/ prefix                                                                    │
│                                                                                                                      │
│ Step 9: Create Blade Views                                                                                           │
│                                                                                                                      │
│ - Template CRUD views (index with DataTable, create/edit forms, show/preview)                                        │
│ - Assignment CRUD views                                                                                              │
│ - Log listing view                                                                                                   │
│                                                                                                                      │
│ Step 10: Register module                                                                                             │
│                                                                                                                      │
│ - Service provider bindings                                                                                          │
│ - Config publishing                                                                                                  │
│ - Route registration                                                                                                 │
│                                                                                                                      │
│ ---                                                                                                                  │
│ Verification Plan                                                                                                    │
│                                                                                                                      │
│ 1. Run php artisan module:list — confirm Notification module is active                                               │
│ 2. Run php artisan migrate — confirm all 3 tables created                                                            │
│ 3. Access /admin/notifications/templates — verify DataTable loads                                                    │
│ 4. Create a test template with Blade variables, verify it saves                                                      │
│ 5. Create an assignment linking an event key to the template                                                         │
│ 6. Call NotificationDispatchService::sendByEvent() from tinker with a test user                                      │
│ 7. Check notification_logs table for the logged entry                                                                │
│ 8. Verify email arrives (using log driver) and SMS sends (using xenon test mode)    