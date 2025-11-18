# 🔧 Technical Details & Coding Patterns

## 📋 Daftar Isi

1. [Coding Patterns & Conventions](#coding-patterns--conventions)
2. [Database Queries & Optimization](#database-queries--optimization)
3. [File Upload Implementation](#file-upload-implementation)
4. [API Implementation](#api-implementation)
5. [Authentication Flow](#authentication-flow)
6. [Error Handling](#error-handling)
7. [Performance Optimization](#performance-optimization)
8. [Testing Strategy](#testing-strategy)

---

## 💻 Coding Patterns & Conventions

### 1. **Controller Pattern**

#### Standard CRUD Controller

```php
class PostController extends Controller
{
    // Index - List dengan pagination & filter
    public function index(Request $request)
    {
        $query = Posts::with(['kategori', 'galery.foto']);
        
        // Filter by search
        if ($request->filled('search')) {
            $query->where('judul', 'like', '%' . $request->search . '%');
        }
        
        $posts = $query->latest('created_at')->paginate(10);
        return view('admin.posts.index', compact('posts'));
    }
    
    // Create - Show form
    public function create()
    {
        $kategoris = Kategori::all();
        return view('admin.posts.create', compact('kategoris'));
    }
    
    // Store - Save new record
    public function store(Request $request)
    {
        $validated = $request->validate([...]);
        $post = Posts::create($validated);
        return redirect()->route('admin.posts.index');
    }
    
    // Edit - Show edit form
    public function edit(Posts $post)
    {
        return view('admin.posts.edit', compact('post'));
    }
    
    // Update - Update record
    public function update(Request $request, Posts $post)
    {
        $validated = $request->validate([...]);
        $post->update($validated);
        return redirect()->route('admin.posts.index');
    }
    
    // Destroy - Delete record
    public function destroy(Posts $post)
    {
        $post->delete();
        return redirect()->route('admin.posts.index');
    }
}
```

**Pattern yang digunakan:**
- ✅ Route Model Binding (`Posts $post`)
- ✅ Request Validation
- ✅ Eager Loading (`with()`)
- ✅ Pagination
- ✅ Redirect after action

### 2. **Service Pattern**

#### Image Optimization Service

```php
class ImageOptimizationService
{
    public static function optimize($file, $maxWidth = 1920, $quality = 85)
    {
        $image = Image::make($file);
        
        // Resize if too large
        if ($image->width() > $maxWidth) {
            $image->resize($maxWidth, null, function ($constraint) {
                $constraint->aspectRatio();
                $constraint->upsize();
            });
        }
        
        // Compress
        return $image->encode('jpg', $quality);
    }
}
```

**Use Case:**
```php
// In Controller
$optimized = ImageOptimizationService::optimize($request->file('foto'));
Storage::disk('public')->put('posts/' . $filename, $optimized);
```

**Benefits:**
- ✅ Reusable code
- ✅ Separation of concerns
- ✅ Easy to test
- ✅ Easy to modify

### 3. **Model Scopes**

#### Query Scopes untuk Filter

```php
class Agenda extends Model
{
    // Scope: Hanya agenda aktif
    public function scopeAktif($query)
    {
        return $query->where('status', 'aktif');
    }
    
    // Scope: Belum kadaluwarsa
    public function scopeBelumKadaluwarsa($query)
    {
        return $query->where('tanggal_selesai', '>=', now());
    }
    
    // Scope: Untuk bulan tertentu
    public function scopeBulanIni($query, $year, $month)
    {
        return $query->whereYear('tanggal_mulai', $year)
                     ->whereMonth('tanggal_mulai', $month);
    }
}
```

**Usage:**
```php
// Chain scopes
$agendas = Agenda::aktif()
    ->belumKadaluwarsa()
    ->bulanIni(2025, 10)
    ->get();
```

**Benefits:**
- ✅ Reusable queries
- ✅ Readable code
- ✅ DRY principle

### 4. **Accessors & Mutators**

#### Model Accessors

```php
class Foto extends Model
{
    // Accessor: Generate URL untuk foto
    public function getUrlAttribute()
    {
        if (!$this->file) {
            return asset('images/placeholder.jpg');
        }
        
        if (Storage::disk('public')->exists('posts/' . $this->file)) {
            return asset('storage/posts/' . $this->file);
        }
        
        return asset('images/placeholder.jpg');
    }
    
    // Accessor: Get path
    public function getPathAttribute()
    {
        return 'posts/' . $this->file;
    }
}
```

**Usage:**
```php
$foto = Foto::find(1);
echo $foto->url;  // Automatically calls getUrlAttribute()
echo $foto->path; // Automatically calls getPathAttribute()
```

### 5. **Form Request Validation**

#### Custom Request Class

```php
class StorePostRequest extends FormRequest
{
    public function rules()
    {
        return [
            'judul' => 'required|string|max:255',
            'isi' => 'required|string',
            'kategori_id' => 'required|exists:kategori,id',
            'status' => 'required|in:draft,published',
            'foto_utama' => 'required|image|mimes:jpeg,png,jpg,gif,webp|max:102400',
        ];
    }
    
    public function messages()
    {
        return [
            'foto_utama.required' => 'Foto utama harus diupload',
            'foto_utama.max' => 'Ukuran foto maksimal 100MB',
        ];
    }
}
```

**Usage:**
```php
public function store(StorePostRequest $request)
{
    // $request sudah validated
    $validated = $request->validated();
}
```

---

## 🗄️ Database Queries & Optimization

### 1. **Eager Loading (N+1 Problem Prevention)**

#### ❌ BAD: N+1 Query Problem

```php
$posts = Posts::all();
foreach ($posts as $post) {
    echo $post->kategori->judul;  // Query untuk setiap post!
    foreach ($post->galery as $galery) {
        foreach ($galery->foto as $foto) {
            echo $foto->file;  // More queries!
        }
    }
}
// Total: 1 + N + N*M queries (very bad!)
```

#### ✅ GOOD: Eager Loading

```php
$posts = Posts::with(['kategori', 'galery.foto'])->get();
foreach ($posts as $post) {
    echo $post->kategori->judul;  // No additional query!
    foreach ($post->galery as $galery) {
        foreach ($galery->foto as $foto) {
            echo $foto->file;  // No additional query!
        }
    }
}
// Total: 3 queries (1 for posts, 1 for kategori, 1 for galery+foto)
```

### 2. **Query Optimization**

#### Select Specific Columns

```php
// ❌ BAD: Select all columns
$agendas = Agenda::all();

// ✅ GOOD: Select only needed columns
$agendas = Agenda::select('id', 'judul', 'tanggal_mulai', 'tanggal_selesai')
    ->get();
```

#### Use Indexes

```php
// Migration: Add index
Schema::table('posts', function (Blueprint $table) {
    $table->index('kategori_id');
    $table->index('status');
    $table->index('created_at');
});
```

### 3. **Pagination**

```php
// Simple pagination
$posts = Posts::paginate(10);

// With filters
$posts = Posts::where('status', 'published')
    ->paginate(10);

// Custom pagination view
$posts = Posts::paginate(10)->withQueryString();
```

### 4. **Database Transactions**

```php
DB::transaction(function () {
    $post = Posts::create([...]);
    $galery = Galery::create(['post_id' => $post->id]);
    Foto::create(['galery_id' => $galery->id, ...]);
    // If any fails, all rollback
});
```

---

## 📤 File Upload Implementation

### 1. **File Upload Flow**

```php
// 1. Validate file
$request->validate([
    'foto_utama' => 'required|image|mimes:jpeg,png,jpg,gif,webp|max:102400'
]);

// 2. Get file
$file = $request->file('foto_utama');

// 3. Generate unique filename
$filename = 'utama_' . time() . '_' . uniqid() . '.' . $file->getClientOriginalExtension();

// 4. Store file
$file->storeAs('posts', $filename, 'public');

// 5. Save to database
Foto::create([
    'galery_id' => $galery->id,
    'file' => $filename,
    'judul' => 'Foto Utama'
]);
```

### 2. **File Validation**

```php
// Validation rules
'foto' => [
    'required',
    'image',                    // Must be image
    'mimes:jpeg,png,jpg,gif,webp',  // Allowed formats
    'max:102400',              // Max 100MB
    'dimensions:min_width=100,min_height=100'  // Min dimensions
]
```

### 3. **Multiple File Upload**

```php
if ($request->hasFile('fotos_galeri')) {
    foreach ($request->file('fotos_galeri') as $index => $foto) {
        $filename = 'galeri_' . time() . '_' . $index . '.' . $foto->getClientOriginalExtension();
        $foto->storeAs('posts', $filename, 'public');
        
        Foto::create([
            'galery_id' => $galery->id,
            'file' => $filename,
            'judul' => $request->input('foto_galeri_judul.' . $index, '')
        ]);
    }
}
```

### 4. **File Deletion**

```php
// Delete file from storage
Storage::disk('public')->delete('posts/' . $foto->file);

// Delete from database
$foto->delete();
```

---

## 🔌 API Implementation

### 1. **RESTful API Structure**

```php
// routes/api.php
Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('posts', PostsController::class);
});
```

**API Endpoints:**
```
GET    /api/posts          → index()
GET    /api/posts/{id}     → show()
POST   /api/posts          → store()
PUT    /api/posts/{id}     → update()
DELETE /api/posts/{id}     → destroy()
```

### 2. **API Controller**

```php
class PostsController extends Controller
{
    public function index()
    {
        $posts = Posts::with('kategori')->get();
        return response()->json($posts);
    }
    
    public function store(Request $request)
    {
        $validated = $request->validate([...]);
        $post = Posts::create($validated);
        return response()->json($post, 201);
    }
    
    public function show(Posts $post)
    {
        return response()->json($post->load('kategori', 'galery.foto'));
    }
    
    public function update(Request $request, Posts $post)
    {
        $validated = $request->validate([...]);
        $post->update($validated);
        return response()->json($post);
    }
    
    public function destroy(Posts $post)
    {
        $post->delete();
        return response()->json(['message' => 'Deleted'], 200);
    }
}
```

### 3. **API Response Format**

```php
// Success response
return response()->json([
    'success' => true,
    'data' => $posts,
    'message' => 'Posts retrieved successfully'
], 200);

// Error response
return response()->json([
    'success' => false,
    'error' => 'Validation failed',
    'errors' => $validator->errors()
], 422);
```

### 4. **API Authentication (Sanctum)**

```php
// Login
$user = User::where('email', $request->email)->first();
$token = $user->createToken('api-token')->plainTextToken;

// Use token
Headers: Authorization: Bearer {token}

// Revoke token
$user->tokens()->delete();
```

---

## 🔐 Authentication Flow

### 1. **Public User Registration Flow**

```
1. User submits registration form
   POST /public/register
   Body: { name, email, password }

2. System creates user (unverified)
   PublicUser::create([...])
   verification_status = 'PENDING'

3. System generates OTP
   $otp = rand(100000, 999999);
   Store in cache: Cache::put("otp_{$email}", $otp, 600);

4. System sends OTP email
   Mail::to($email)->send(new OtpMail($otp));

5. User verifies OTP
   POST /public/register/verify
   Body: { email, otp }

6. System verifies OTP
   if (Cache::get("otp_{$email}") == $otp) {
       $user->markEmailAsVerified();
   }

7. User can now login
   POST /public/login
```

### 2. **Google OAuth Flow**

```
1. User clicks "Login with Google"
   GET /auth/google

2. Redirect to Google
   GoogleController@redirectToGoogle
   → Redirect to Google OAuth

3. User authorizes
   Google shows consent screen

4. Google redirects back
   GET /auth/google/callback?code=...

5. System exchanges code for token
   $user = Socialite::driver('google')->user();

6. System creates/updates user
   PublicUser::updateOrCreate([
       'google_id' => $user->id
   ], [
       'name' => $user->name,
       'email' => $user->email,
       'avatar' => $user->avatar,
       'verification_status' => 'VERIFIED'
   ]);

7. Login user
   Auth::guard('public')->login($user);
```

### 3. **Password Reset Flow**

```
1. User requests reset
   POST /forgot-password
   Body: { email }

2. System generates OTP
   $otp = rand(100000, 999999);
   Cache::put("reset_otp_{$email}", $otp, 600);

3. System sends OTP email
   Mail::to($email)->send(new ResetPasswordMail($otp));

4. User verifies OTP
   POST /password/verify-otp
   Body: { email, otp }

5. System verifies OTP
   if (Cache::get("reset_otp_{$email}") == $otp) {
       Cache::put("reset_allowed_{$email}", true, 600);
   }

6. User resets password
   POST /reset-password
   Body: { email, password, password_confirmation }

7. System checks permission
   if (Cache::get("reset_allowed_{$email}")) {
       $user->update(['password' => Hash::make($password)]);
       Cache::forget("reset_allowed_{$email}");
   }
```

---

## ⚠️ Error Handling

### 1. **Try-Catch Blocks**

```php
try {
    $post = Posts::findOrFail($id);
    $post->delete();
    return redirect()->back()->with('success', 'Post deleted');
} catch (\Exception $e) {
    Log::error('Error deleting post: ' . $e->getMessage());
    return redirect()->back()->with('error', 'Failed to delete post');
}
```

### 2. **Custom Exception Handling**

```php
// In bootstrap/app.php
->withExceptions(function (Exceptions $exceptions) {
    $exceptions->render(function (ModelNotFoundException $e) {
        return response()->json([
            'error' => 'Resource not found'
        ], 404);
    });
})
```

### 3. **Validation Errors**

```php
$validated = $request->validate([
    'email' => 'required|email|unique:users'
]);

// If validation fails, Laravel automatically:
// - Returns 422 status
// - Returns JSON with errors (for API)
// - Redirects back with errors (for web)
```

### 4. **Logging**

```php
// Log info
Log::info('User logged in', ['user_id' => $user->id]);

// Log warning
Log::warning('Failed login attempt', ['email' => $request->email]);

// Log error
Log::error('Database error', ['error' => $e->getMessage()]);
```

---

## ⚡ Performance Optimization

### 1. **Caching**

```php
// Cache query result
$posts = Cache::remember('posts_published', 3600, function () {
    return Posts::where('status', 'published')->get();
});

// Cache config
php artisan config:cache

// Cache routes
php artisan route:cache

// Cache views
php artisan view:cache
```

### 2. **Lazy Loading Images**

```html
<img src="{{ $foto->url }}" 
     loading="lazy" 
     alt="{{ $post->judul }}">
```

### 3. **Pagination**

```php
// Instead of loading all
$posts = Posts::all();  // ❌ Bad

// Use pagination
$posts = Posts::paginate(10);  // ✅ Good
```

### 4. **Database Indexing**

```php
// Add indexes for frequently queried columns
Schema::table('posts', function (Blueprint $table) {
    $table->index('status');
    $table->index('kategori_id');
    $table->index('created_at');
});
```

### 5. **Image Optimization**

```php
// Resize large images
$image = Image::make($file);
if ($image->width() > 1920) {
    $image->resize(1920, null, function ($constraint) {
        $constraint->aspectRatio();
    });
}
```

---

## 🧪 Testing Strategy

### 1. **Feature Tests**

```php
// tests/Feature/PostTest.php
test('admin can create post', function () {
    $admin = User::factory()->create(['is_admin' => true]);
    
    $response = $this->actingAs($admin)
        ->post('/admin/posts', [
            'judul' => 'Test Post',
            'isi' => 'Test content',
            'kategori_id' => 1,
            'status' => 'published'
        ]);
    
    $response->assertRedirect();
    $this->assertDatabaseHas('posts', ['judul' => 'Test Post']);
});
```

### 2. **Unit Tests**

```php
// tests/Unit/PostModelTest.php
test('post belongs to kategori', function () {
    $kategori = Kategori::factory()->create();
    $post = Posts::factory()->create(['kategori_id' => $kategori->id]);
    
    expect($post->kategori)->toBeInstanceOf(Kategori::class);
    expect($post->kategori->id)->toBe($kategori->id);
});
```

### 3. **API Tests**

```php
test('api returns posts', function () {
    $user = User::factory()->create();
    $token = $user->createToken('test')->plainTextToken;
    
    $response = $this->withHeaders([
        'Authorization' => 'Bearer ' . $token
    ])->get('/api/posts');
    
    $response->assertStatus(200)
             ->assertJsonStructure(['data']);
});
```

---

## 📊 Code Metrics

### Lines of Code (Approximate)
- **Controllers**: ~3,000 lines
- **Models**: ~500 lines
- **Views**: ~5,000 lines
- **Migrations**: ~1,000 lines
- **Total**: ~9,500 lines

### Database Tables
- **Total Tables**: 13
- **Relationships**: 20+

### API Endpoints
- **Web Routes**: 50+
- **API Routes**: 6 resources

---

**Dokumentasi teknis ini melengkapi DOCUMENTATION.md dengan detail implementasi coding patterns dan best practices.**

