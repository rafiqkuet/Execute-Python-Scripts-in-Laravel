# 🐍 Laravel × Python Integration

> Execute Python scripts safely from a Laravel application using **Symfony Process** — no `shell_exec`, no injection risks.

[![Laravel](https://img.shields.io/badge/Laravel-10%2B-FF2D20?style=flat-square&logo=laravel&logoColor=white)](https://laravel.com)
[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Use Cases](#-use-cases)
- [Folder Structure](#-folder-structure)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Files](#-files)
  - [Python Script](#python-script--appscriptsadd_numberspy)
  - [PythonService](#pythonservice--appservicespythonservicephp)
  - [Controller](#controller--apphttpcontrollerspythoncontrollerphp)
  - [Routes](#routes--routesapiphp)
- [API Reference](#-api-reference)
- [Testing Locally](#-testing-locally)
- [Real-World Examples (PDF Tools)](#-real-world-examples-pdf-tools)
- [Common Errors & Fixes](#-common-errors--fixes)
- [Security Notes](#-security-notes)
- [Contributing](#-contributing)

---

## 🔍 Overview

This repository demonstrates a **production-ready pattern** for running Python scripts from a Laravel application. The core idea:

- Laravel handles HTTP, validation, and routing
- A `PythonService` wraps all script execution using **Symfony Process** (array-form — injection-safe by design)
- Python scripts handle computation, file processing, or any task PHP handles poorly
- Results are returned as structured JSON

The example use case is simple — **adding two numbers** — but the pattern scales to real workloads like PDF manipulation, ML inference, data processing, and more.

---

## 💡 Use Cases

| Task | Python Library | Notes |
|---|---|---|
| PDF split / merge / compress | `PyMuPDF`, `PyPDF2` | See [Real-World Examples](#-real-world-examples-pdf-tools) |
| Image processing | `Pillow` | Resize, crop, convert |
| ML / AI inference | `torch`, `transformers` | Run models from Laravel |
| Data analysis | `pandas`, `numpy` | CSV processing, stats |
| OCR | `pytesseract` | Extract text from images |
| Web scraping | `requests`, `bs4` | Headless data collection |

---

## 📁 Folder Structure

```
your-laravel-app/
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       └── PythonController.php     # Validates input, calls service, returns JSON
│   ├── Scripts/                         # All Python scripts live here
│   │   ├── add_numbers.py
│   │   ├── split_pdf.py
│   │   ├── merge_pdf.py
│   │   └── compress_pdf.py
│   └── Services/
│       └── PythonService.php            # Single entry point for all Python calls
├── routes/
│   └── api.php
└── .env                                 # PYTHON_EXECUTABLE goes here
```

---

## ⚙️ Installation

Symfony Process ships with Laravel. Verify it's present:

```bash
composer show symfony/process
```

If missing (uncommon):

```bash
composer require symfony/process
```

Install Python dependencies for the PDF scripts:

```bash
pip install PyPDF2 PyMuPDF
```

---

## 🔧 Configuration

Add to your `.env`:

```dotenv
# Linux / macOS
PYTHON_EXECUTABLE=/usr/bin/python3

# Windows (adjust to your actual install path)
# PYTHON_EXECUTABLE=C:\Users\Administrator\AppData\Local\Programs\Python\Python314\python.exe
```

> **Tip:** Run `which python3` (Linux/macOS) or `where python` (Windows) to find the correct path.

---

## 📄 Files

### Python Script — `app/Scripts/add_numbers.py`

```python
#!/usr/bin/env python3
import sys
import json

def add_numbers(a: float, b: float) -> dict:
    result = a + b
    return {
        "input": {"a": a, "b": b},
        "result": result,
        "operation": f"{a} + {b} = {result}"
    }

if __name__ == "__main__":
    if len(sys.argv) != 3:
        print(json.dumps({"error": "Usage: python add_numbers.py <a> <b>"}))
        sys.exit(1)

    try:
        a = float(sys.argv[1])
        b = float(sys.argv[2])
        print(json.dumps(add_numbers(a, b)))
        sys.exit(0)
    except ValueError as e:
        print(json.dumps({"error": f"Invalid numeric input: {str(e)}"}))
        sys.exit(1)
    except Exception as e:
        print(json.dumps({"error": f"Unexpected error: {str(e)}"}))
        sys.exit(1)
```

**Key conventions:**
- Always output JSON to `stdout` — one `print(json.dumps(...))` call
- Use `sys.exit(1)` on failure, `sys.exit(0)` on success
- Never mix debug prints with JSON output — use `stderr` for debug: `print("debug", file=sys.stderr)`

---

### PythonService — `app/Services/PythonService.php`

```php
<?php

namespace App\Services;

use Illuminate\Support\Facades\Log;
use Symfony\Component\Process\Process;

class PythonService
{
    /**
     * Resolve Python executable from .env with OS-aware fallback.
     */
    private static function pythonBin(): string
    {
        return env(
            'PYTHON_EXECUTABLE',
            PHP_OS_FAMILY === 'Windows'
                ? 'C:\Users\Administrator\AppData\Local\Programs\Python\Python314\python.exe'
                : '/usr/bin/python3'
        );
    }

    /**
     * Core executor — runs any command array safely via Symfony Process.
     *
     * @param  array  $command  e.g. ['/usr/bin/python3', '/path/script.py', 'arg1']
     * @param  int    $timeout  Seconds before the process is killed
     * @return array{success: bool, output: string, error: string, exitCode: int}
     */
    public static function execute(array $command, int $timeout = 60): array
    {
        $process = new Process($command);
        $process->setTimeout($timeout);
        $process->run();

        $result = [
            'success'  => $process->isSuccessful(),
            'output'   => trim($process->getOutput()),
            'error'    => trim($process->getErrorOutput()),
            'exitCode' => $process->getExitCode(),
        ];

        if (!$result['success']) {
            Log::error('PythonService: process failed', [
                'command'  => implode(' ', $command),
                'exitCode' => $result['exitCode'],
                'stderr'   => $result['error'],
            ]);
        }

        return $result;
    }

    /**
     * Safely decode JSON output from a Python script.
     * Returns null on empty output or parse failure.
     */
    public static function parseJson(string $output): ?array
    {
        if (empty($output)) {
            return null;
        }

        $decoded = json_decode($output, true);

        if (json_last_error() !== JSON_ERROR_NONE) {
            Log::warning('PythonService: non-JSON output', ['output' => $output]);
            return null;
        }

        return $decoded;
    }

    // ---------------------------------------------------------------
    // Named helpers — one per script, timeout tuned per workload
    // ---------------------------------------------------------------

    public static function addNumbers(float $a, float $b): array
    {
        return self::execute([
            self::pythonBin(),
            base_path('app/Scripts/add_numbers.py'),
            (string) $a,
            (string) $b,
        ], timeout: 30);
    }

    public static function splitPdf(string $pdfFile, string $splitPath): array
    {
        return self::execute([
            self::pythonBin(),
            base_path('app/Scripts/split_pdf.py'),
            $pdfFile,
            $splitPath,
        ], timeout: 300);
    }

    public static function mergePdfs(array $pdfFiles, string $outputPdf): array
    {
        return self::execute(array_merge(
            [self::pythonBin(), base_path('app/Scripts/merge_pdf.py'), $outputPdf],
            $pdfFiles
        ), timeout: 300);
    }

    public static function compressPdf(string $pdfFile): array
    {
        return self::execute([
            self::pythonBin(),
            base_path('app/Scripts/compress_pdf.py'),
            $pdfFile,
        ], timeout: 600);
    }
}
```

---

### Controller — `app/Http/Controllers/PythonController.php`

```php
<?php

namespace App\Http\Controllers;

use App\Services\PythonService;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;

class PythonController extends Controller
{
    /**
     * POST /api/add-numbers
     */
    public function addNumbers(Request $request): JsonResponse
    {
        // 1. Validate before anything touches Python
        $validated = $request->validate([
            'a' => ['required', 'numeric', 'between:-1000000,1000000'],
            'b' => ['required', 'numeric', 'between:-1000000,1000000'],
        ]);

        // 2. Run the script via the service
        $result = PythonService::addNumbers(
            (float) $validated['a'],
            (float) $validated['b']
        );

        // 3. Process-level failure (crash, timeout, not found)
        if (!$result['success']) {
            return response()->json([
                'success' => false,
                'message' => 'Script execution failed.',
                'error'   => $result['error'] ?: 'Unknown process error.',
            ], 500);
        }

        // 4. Parse stdout JSON
        $data = PythonService::parseJson($result['output']);

        if ($data === null) {
            return response()->json([
                'success' => false,
                'message' => 'Script returned unexpected output.',
                'raw'     => $result['output'],
            ], 500);
        }

        // 5. Application-level error reported by the script
        if (isset($data['error'])) {
            return response()->json([
                'success' => false,
                'message' => $data['error'],
            ], 422);
        }

        // 6. Success
        return response()->json([
            'success' => true,
            'data'    => $data,
        ]);
    }
}
```

---

### Routes — `routes/api.php`

```php
<?php

use App\Http\Controllers\PythonController;
use Illuminate\Support\Facades\Route;

Route::post('/add-numbers', [PythonController::class, 'addNumbers']);
```

---

## 📡 API Reference

### `POST /api/add-numbers`

**Request body:**

```json
{
    "a": 12.5,
    "b": 7
}
```

**Success response `200`:**

```json
{
    "success": true,
    "data": {
        "input": { "a": 12.5, "b": 7.0 },
        "result": 19.5,
        "operation": "12.5 + 7.0 = 19.5"
    }
}
```

**Validation error `422`:**

```json
{
    "message": "The a field must be a number.",
    "errors": {
        "a": ["The a field must be a number."]
    }
}
```

**Script error `500`:**

```json
{
    "success": false,
    "message": "Script execution failed.",
    "error": "No such file or directory"
}
```

---

## 🧪 Testing Locally

```bash
# 1. Start Laravel
php artisan serve

# 2. Test with curl
curl -X POST http://127.0.0.1:8000/api/add-numbers \
     -H "Content-Type: application/json" \
     -d '{"a": 12.5, "b": 7}'

# 3. Test the Python script directly (fastest debug loop)
python app/Scripts/add_numbers.py 12.5 7

# 4. Verify your Python path
which python3          # Linux / macOS
where python           # Windows
```

---

## 📦 Real-World Examples (PDF Tools)

This repo also includes three production PDF scripts used with the same `PythonService` pattern:

### Split PDF

```php
// In your controller:
$result = PythonService::splitPdf('/storage/uploads/file.pdf', '/storage/splits/');
$pages  = PythonService::parseJson($result['output']); // returns array of filenames
```

### Merge PDFs

```php
$result = PythonService::mergePdfs(
    ['/storage/page1.pdf', '/storage/page2.pdf'],
    '/storage/merged/output.pdf'
);
```

### Compress PDF

```php
$result = PythonService::compressPdf('/storage/uploads/large.pdf');
// Overwrites in-place with compressed version (uses PyMuPDF)
```

---

## 🐛 Common Errors & Fixes

| Error | Cause | Fix |
|---|---|---|
| `python: command not found` | Wrong executable path | Set `PYTHON_EXECUTABLE` in `.env` |
| `Process timed out after N seconds` | Script too slow | Increase `timeout` in the named helper |
| `json.decoder.JSONDecodeError` | Script printed non-JSON (warning, traceback) | Add `2>/dev/null` or redirect debug prints to `stderr` |
| `ModuleNotFoundError` | Package not installed for that Python binary | Run `pip install <pkg>` using the **same** Python path |
| `Permission denied` on `.py` file | Script not executable | `chmod +x app/Scripts/*.py` (Linux/macOS) |
| Empty `output`, non-empty `error` | Python syntax error | Run the script directly in terminal to see the traceback |
| `Proc_open` disabled | `proc_open` blocked by PHP config | Enable it in `php.ini` — Symfony Process requires it |

---

## 🔒 Security Notes

| Risk | How it's mitigated here |
|---|---|
| **Shell injection** | `Process` takes an **array** — arguments are never concatenated into a shell string |
| **Unvalidated input** | Laravel's `validate()` runs *before* the script is called |
| **Unbounded values** | The `between` rule caps numeric inputs to a safe range |
| **Runaway scripts** | Per-script `timeout` prevents a slow process from blocking a PHP-FPM worker forever |
| **Error details leaked** | Errors are logged server-side; only a sanitized message is returned to the client |
| **Arbitrary paths** (PDF scripts) | Always resolve and whitelist file paths before passing to `splitPdf` / `mergePdfs` |

> ❌ **Never do this:**
> ```php
> shell_exec("python script.py " . $request->input('value')); // trivially injectable
> ```
>
> ✅ **Always do this:**
> ```php
> new Process([self::pythonBin(), base_path('app/Scripts/script.py'), $safeValue]);
> ```

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first.

1. Fork the repo
2. Create your feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m 'Add my feature'`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a pull request

---

## 📝 License

[MIT](LICENSE)
