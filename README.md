<?php
/**
 * Charmo University Academic Quality Assurance Platform
 * Improved & Fixed Version + Dark/Light Theme & Dynamic Gradients + University Info Drawer
 * University of Charmo, Chamchamal, Sulaymaniyah, Kurdistan Region of Iraq
 */

// ──────────────────────────────────────────────────────────────
// 0. BOOTSTRAP
// ──────────────────────────────────────────────────────────────
ini_set('display_errors', 0);
error_reporting(E_ALL);

if (session_status() === PHP_SESSION_NONE) {
    session_set_cookie_params([
        'lifetime' => 0,
        'path'     => '/',
        'secure'   => isset($_SERVER['HTTPS']),
        'httponly' => true,
        'samesite' => 'Lax',
    ]);
    session_start();
}

// ──────────────────────────────────────────────────────────────
// 1. CONFIGURATION & MULTI-LANGUAGE SUPPORT
// ──────────────────────────────────────────────────────────────
define('DB_HOST', 'localhost');
define('DB_NAME', 'charmo_academic_qa');
define('DB_USER', 'root');
define('DB_PASS', '');
define('APP_VERSION', '2.2.0');

$languages   = ['en' => 'English', 'ku' => 'کوردی'];
$default_lang = 'ku';

if (isset($_GET['lang']) && array_key_exists($_GET['lang'], $languages)) {
    $_SESSION['lang'] = $_GET['lang'];
}
$current_lang = $_SESSION['lang'] ?? $default_lang;

// ── Translation helper ──────────────────────────────────────
function __($text, $lang = null): string {
    global $current_lang;
    $lang = $lang ?? $current_lang;

    static $translations = null;
    if ($translations === null) {
        $translations = [
            'en' => [
                'welcome'               => 'Welcome to Charmo University Academic QA Platform',
                'dashboard'             => 'Dashboard',
                'evaluations'           => 'Evaluations',
                'results'               => 'Results',
                'admin'                 => 'Admin Panel',
                'login'                 => 'Login',
                'register'              => 'Register',
                'logout'                => 'Logout',
                'email'                 => 'Email Address',
                'password'              => 'Password',
                'name'                  => 'Full Name',
                'department'            => 'Department',
                'submit'                => 'Submit Evaluation',
                'save'                  => 'Save',
                'cancel'                => 'Cancel',
                'create_evaluation'     => 'Create New Evaluation',
                'questions'             => 'Questions',
                'add_question'          => 'Add Question',
                'question_text'         => 'Question Text',
                'question_type'         => 'Question Type',
                'multiple_choice'       => 'Multiple Choice',
                'text_answer'           => 'Text Answer',
                'rating'                => 'Rating (1-5)',
                'add_option'            => 'Add Option',
                'required'              => 'Required',
                'active_evaluations'    => 'Active Evaluations',
                'no_evaluations'        => 'No evaluations available',
                'description'           => 'Description',
                'deadline'              => 'Deadline',
                'status'                => 'Status',
                'active'                => 'Active',
                'closed'                => 'Closed',
                'expired'               => 'Expired',
                'welcome_message'       => 'Academic Quality Assurance at Charmo University',
                'subtitle'              => 'A professional platform for collecting and analysing academic feedback',
                'charmo_university'     => 'Charmo University – Chamchamal, Sulaymaniyah',
                'kurdistan_iraq'        => 'Kurdistan Region of Iraq',
                'view_results'          => 'View Results',
                'total_responses'       => 'Total Responses',
                'average_rating'        => 'Average Rating',
                'response_distribution' => 'Response Distribution',
                'back'                  => 'Back',
                'academic_year'         => 'Academic Year',
                'semester'              => 'Semester',
                'statistics'            => 'Statistics',
                'export'                => 'Export CSV',
                'filters'               => 'Filters',
                'apply'                 => 'Apply',
                'clear'                 => 'Clear',
                'search'                => 'Search',
                'no_results'            => 'No results found',
                'loading'               => 'Loading…',
                'confirm_delete'        => 'Are you sure you want to delete this? This cannot be undone.',
                'success'               => 'Operation completed successfully',
                'error'                 => 'An error occurred',
                'required_field'        => 'This field is required',
                'student_id'            => 'Student ID',
                'responses'             => 'responses',
                'toggle'                => 'Toggle Status',
                'no_text_responses'     => 'No text responses yet',
                'no_evaluations_found'  => 'No evaluations found',
                'select_semester'       => 'Select Semester',
                'select_option'         => 'Select an option',
                'semester_1' => 'Semester 1', 'semester_2' => 'Semester 2',
                'semester_3' => 'Semester 3', 'semester_4' => 'Semester 4',
                'semester_5' => 'Semester 5', 'semester_6' => 'Semester 6',
                'semester_7' => 'Semester 7', 'semester_8' => 'Semester 8',
                'No account'  => 'No account?',
                'Have an account' => 'Already have an account?',
                'Invalid email or password.' => 'Invalid email or password.',
                'Password must be at least 6 characters.' => 'Password must be at least 6 characters.',
                'Email already registered.' => 'Email already registered.',
                'Evaluation created successfully'      => 'Evaluation created successfully',
                'Failed to create evaluation'          => 'Failed to create evaluation',
                'You have already submitted this evaluation' => 'You have already submitted this evaluation',
                'Evaluation submitted successfully'    => 'Evaluation submitted successfully',
                'Error submitting evaluation'          => 'Error submitting evaluation',
                'Status updated'   => 'Status updated',
                'Evaluation deleted' => 'Evaluation deleted successfully',
                'Total Evaluations'   => 'Total Evaluations',
                'Active Evaluations'  => 'Active Evaluations',
                'Total Responses'     => 'Total Responses',
                'Total Students'      => 'Total Students',
                'Recent Evaluations'  => 'Recent Evaluations',
                'Title'     => 'Title',
                'Status'    => 'Status',
                'Responses' => 'Responses',
                'Deadline'  => 'Deadline',
                'Actions'   => 'Actions',
                'No deadline'            => 'No deadline',
                'Completed Evaluations'  => 'Completed Evaluations',
                'Pending Evaluations'    => 'Pending Evaluations',
                'No responses yet'       => 'No responses yet',
                'Evaluation Details'     => 'Evaluation Details',
                'No questions added'     => 'No questions added yet. Use the buttons above to add questions.',
                'Answer'      => 'Answer',
                'Count'       => 'Count',
                'Percentage'  => 'Percentage',
                'delete'      => 'Delete',
                'Overall Avg' => 'Overall Avg.',
                'chart_view'  => 'Chart',
                'table_view'  => 'Table',
                'Your submissions' => 'Your Submissions',
                'csrf_error'   => 'Security token mismatch. Please refresh and try again.',
                'Invalid semester or deadline.' => 'Invalid semester or deadline.',
                'toggle_theme' => 'Toggle Theme',
                'about_charmo' => 'About Charmo',
                'established'  => 'Established',
                'location'     => 'Location',
                'leadership'   => 'Leadership & Staff',
                'social_links' => 'Info Center & Links',
                // NEW: Domain validation message
                'email_domain_invalid' => 'Only @chu.edu.iq email addresses are allowed for registration.',
            ],
            'ku' => [
                'welcome'               => 'بەخێربێیت بۆ پلاتفۆڕمی ئەکادیمی دڵنیایی کوالێتی زانکۆی چەرمۆ',
                'dashboard'             => 'داشبۆرد',
                'evaluations'           => 'هەڵسەنگاندنەکان',
                'results'               => 'ئەنجامەکان',
                'admin'                 => 'پانێلی بەڕێوەبردن',
                'login'                 => 'چوونەژوورەوە',
                'register'              => 'تۆمارکردن',
                'logout'                => 'چوونەدەرەوە',
                'email'                 => 'ئیمەیڵ',
                'password'              => 'وشەی نهێنی',
                'name'                  => 'ناوی تەواو',
                'department'            => 'بەش',
                'submit'                => 'ناردنی هەڵسەنگاندن',
                'save'                  => 'پاشەکەوتکردن',
                'cancel'                => 'ڕەتکردنەوە',
                'create_evaluation'     => 'دروستکردنی هەڵسەنگاندنی نوێ',
                'questions'             => 'پرسیارەکان',
                'add_question'          => 'زیادکردنی پرسیار',
                'question_text'         => 'تێکستی پرسیار',
                'question_type'         => 'جۆری پرسیار',
                'multiple_choice'       => 'هەڵبژاردنی فرە',
                'text_answer'           => 'وەڵامی نووسین',
                'rating'                => 'هەڵسەنگاندن (١-٥)',
                'add_option'            => 'زیادکردنی بژاردە',
                'required'              => 'پێویستە',
                'active_evaluations'    => 'هەڵسەنگاندنە چالاکەکان',
                'no_evaluations'        => 'هیچ هەڵسەنگاندنێک نییە',
                'description'           => 'وەسف',
                'deadline'              => 'کۆتایی',
                'status'                => 'بار',
                'active'                => 'چالاک',
                'closed'                => 'داخراو',
                'expired'               => 'بەسەرچوو',
                'welcome_message'       => 'دڵنیایی کوالێتی ئەکادیمی لە زانکۆی چەرمۆ',
                'subtitle'              => 'پلاتفۆڕمێکی پیشەیی بۆ کۆکردنەوە و شیکردنەوەی فیدباکی ئەکادیمی',
                'charmo_university'     => 'زانکۆی چەرمۆ – چەمچەماڵ، سلێمانی',
                'kurdistan_iraq'        => 'هەرێمی کوردستانی عێراق',
                'view_results'          => 'بینینی ئەنجامەکان',
                'total_responses'       => 'کۆی وەڵامەکان',
                'average_rating'        => 'تێکڕای هەڵسەنگاندن',
                'response_distribution' => 'دابەشکردنی وەڵامەکان',
                'back'                  => 'گەڕانەوە',
                'academic_year'         => 'ساڵی ئەکادیمی',
                'semester'              => 'وەرز',
                'statistics'            => 'ئامار',
                'export'                => 'هەناردەی CSV',
                'filters'               => 'فلتەرەکان',
                'apply'                 => 'جێبەجێکردن',
                'clear'                 => 'سڕینەوە',
                'search'                => 'گەڕان',
                'no_results'            => 'هیچ ئەنجامێک نەدۆزرایەوە',
                'loading'               => 'چاوەڕوانبە…',
                'confirm_delete'        => 'دڵنیایت لە سڕینەوەی ئەمە؟ ئەم کارە گەڕانەوەی نییە.',
                'success'               => 'کارەکە بە سەرکەوتوی ئەنجامدرا',
                'error'                 => 'هەڵە ڕویدا',
                'required_field'        => 'ئەم خانەیە پێویستە',
                'student_id'            => 'ژمارەی قوتابی',
                'responses'             => 'وەڵام',
                'toggle'                => 'گۆڕینی بار',
                'no_text_responses'     => 'هیچ وەڵامێکی نووسراو نییە',
                'no_evaluations_found'  => 'هیچ هەڵسەنگاندنێک نەدۆزرایەوە',
                'select_semester'       => 'وەرز هەڵبژێرە',
                'select_option'         => 'بژاردەیەک هەڵبژێرە',
                'semester_1' => 'وەرزی ١', 'semester_2' => 'وەرزی ٢',
                'semester_3' => 'وەرزی ٣', 'semester_4' => 'وەرزی ٤',
                'semester_5' => 'وەرزی ٥', 'semester_6' => 'وەرزی ٦',
                'semester_7' => 'وەرزی ٧', 'semester_8' => 'وەرزی ٨',
                'No account'  => 'هەژماری نییە؟',
                'Have an account' => 'هەژمارت هەیە؟',
                'Invalid email or password.' => 'ئیمەیڵ یان وشەی نهێنی هەڵەیە.',
                'Password must be at least 6 characters.' => 'وشەی نهێنی دەبێت لانیکەم ٦ پیت بێت.',
                'Email already registered.' => 'ئەم ئیمەیڵە پێشتر تۆمارکراوە.',
                'Evaluation created successfully'     => 'هەڵسەنگاندن بە سەرکەوتوی دروستکرا',
                'Failed to create evaluation'         => 'دروستکردنی هەڵسەنگاندن سەرکەوتوو نەبوو',
                'You have already submitted this evaluation' => 'تۆ پێشتر ئەم هەڵسەنگاندنەت نێردووە',
                'Evaluation submitted successfully'   => 'هەڵسەنگاندن بە سەرکەوتوی نێردرا',
                'Error submitting evaluation'         => 'هەڵە لە ناردنی هەڵسەنگاندن',
                'Status updated'   => 'بار نوێکرایەوە',
                'Evaluation deleted' => 'هەڵسەنگاندن سڕایەوە',
                'Total Evaluations'  => 'کۆی هەڵسەنگاندنەکان',
                'Active Evaluations' => 'هەڵسەنگاندنە چالاکەکان',
                'Total Responses'    => 'کۆی وەڵامەکان',
                'Total Students'     => 'کۆی قوتابیەکان',
                'Recent Evaluations' => 'هەڵسەنگاندنە دوایینەکان',
                'Title'     => 'ناونیشان',
                'Status'    => 'بار',
                'Responses' => 'وەڵامەکان',
                'Deadline'  => 'کۆتایی',
                'Actions'   => 'کردارەکان',
                'No deadline'            => 'کۆتایی نییە',
                'Completed Evaluations'  => 'هەڵسەنگاندنە تەواوبووەکان',
                'Pending Evaluations'    => 'هەڵسەنگاندنە چاوەڕوانەکان',
                'No responses yet'       => 'هێشتا هیچ وەڵامێک نییە',
                'Evaluation Details'     => 'وردەکاری هەڵسەنگاندن',
                'No questions added'     => 'هیچ پرسیارێک زیادنەکراوە. دوگمەکانی سەرەوە بەکاربهێنە.',
                'Answer'      => 'وەڵام',
                'Count'       => 'ژمارە',
                'Percentage'  => 'ڕێژە',
                'delete'      => 'سڕینەوە',
                'Overall Avg' => 'تێکڕای گشتی',
                'chart_view'  => 'نموودار',
                'table_view'  => 'خشتە',
                'Your submissions'  => 'نێردراوەکانت',
                'csrf_error'   => 'نیشانەی ئەمنیەت هەڵەیە. تکایە نوێیبکەرەوە.',
                'Invalid semester or deadline.' => 'وەرز یان کۆتایی هەڵەیە.',
                'toggle_theme' => 'گۆڕینی ڕەنگ',
                'about_charmo' => 'دەربارەی چەرمۆ',
                'established'  => 'دامەزراندن',
                'location'     => 'ناونیشان',
                'leadership'   => 'سەرکردایەتی و ستاف',
                'social_links' => 'ناوەندی زانیاری و بەستەرەکان',
                // NEW: Domain validation message
                'email_domain_invalid' => 'تەنها ئیمەیڵی @chu.edu.iq ڕێگەپێدراوە بۆ تۆمارکردن.',
            ],
        ];
    }

    return $translations[$lang][$text] ?? $text;
}

function languageSelector(): string {
    global $languages, $current_lang;
    $html = '<div class="language-selector">';
    $params = $_GET;
    foreach ($languages as $code => $name) {
        $params['lang'] = $code;
        $active = ($code === $current_lang) ? 'active' : '';
        $url    = '?' . http_build_query($params);
        $html  .= "<a href='" . htmlspecialchars($url, ENT_QUOTES) . "' class='lang-btn {$active}'>{$name}</a>";
    }
    $html .= '</div>';
    return $html;
}

// ──────────────────────────────────────────────────────────────
// 2. DATABASE INITIALISATION
// ──────────────────────────────────────────────────────────────
function getDB(): PDO {
    static $db = null;
    if ($db) return $db;
    try {
        $pdo = new PDO(
            "mysql:host=" . DB_HOST . ";charset=utf8mb4",
            DB_USER, DB_PASS,
            [
                PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
                PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                PDO::MYSQL_ATTR_INIT_COMMAND => "SET NAMES utf8mb4 COLLATE utf8mb4_unicode_ci",
            ]
        );

        $pdo->exec("CREATE DATABASE IF NOT EXISTS `" . DB_NAME . "` CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci");
        $pdo->exec("USE `" . DB_NAME . "`");

        $tableExists = (int)$pdo->query(
            "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema='" . DB_NAME . "' AND table_name='users'"
        )->fetchColumn();
        if ($tableExists === 0) {
            initDatabaseSchema($pdo);
        }

        $db = $pdo;
        return $db;
    } catch (Exception $e) {
        die('<div style="font-family:monospace;padding:2rem;color:red;">Database connection failed: ' . htmlspecialchars($e->getMessage()) . '</div>');
    }
}

function initDatabaseSchema(PDO $db): void {
    $db->exec("CREATE TABLE IF NOT EXISTS users (
        id           INT AUTO_INCREMENT PRIMARY KEY,
        name         JSON NOT NULL,
        email        VARCHAR(200) NOT NULL UNIQUE,
        password     VARCHAR(255) NOT NULL,
        role         ENUM('admin','student') NOT NULL DEFAULT 'student',
        department   VARCHAR(100),
        academic_year VARCHAR(20),
        semester     INT DEFAULT 1,
        student_id   VARCHAR(50),
        created_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    ) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci");

    $db->exec("CREATE TABLE IF NOT EXISTS evaluations (
        id           INT AUTO_INCREMENT PRIMARY KEY,
        title        JSON NOT NULL,
        description  JSON,
        academic_year VARCHAR(20),
        semester     INT DEFAULT 1,
        status       ENUM('active','closed') NOT NULL DEFAULT 'active',
        created_by   INT NOT NULL,
        deadline     DATE,
        created_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        FOREIGN KEY (created_by) REFERENCES users(id) ON DELETE CASCADE
    ) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci");

    $db->exec("CREATE TABLE IF NOT EXISTS questions (
        id             INT AUTO_INCREMENT PRIMARY KEY,
        evaluation_id  INT NOT NULL,
        text           JSON NOT NULL,
        type           ENUM('rating','choice','text') NOT NULL DEFAULT 'rating',
        options        JSON,
        is_required    TINYINT(1) DEFAULT 1,
        question_order INT DEFAULT 0,
        category       VARCHAR(50) DEFAULT 'general',
        FOREIGN KEY (evaluation_id) REFERENCES evaluations(id) ON DELETE CASCADE
    ) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci");

    $db->exec("CREATE TABLE IF NOT EXISTS responses (
        id            INT AUTO_INCREMENT PRIMARY KEY,
        evaluation_id INT NOT NULL,
        user_id       INT,
        department    VARCHAR(100),
        academic_year VARCHAR(20),
        semester      INT,
        submitted_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        FOREIGN KEY (evaluation_id) REFERENCES evaluations(id) ON DELETE CASCADE,
        FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL
    ) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci");

    $db->exec("CREATE TABLE IF NOT EXISTS answers (
        id           INT AUTO_INCREMENT PRIMARY KEY,
        response_id  INT NOT NULL,
        question_id  INT NOT NULL,
        answer       TEXT,
        rating_value TINYINT,
        FOREIGN KEY (response_id) REFERENCES responses(id) ON DELETE CASCADE,
        FOREIGN KEY (question_id) REFERENCES questions(id) ON DELETE CASCADE
    ) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci");

    $db->exec("CREATE TABLE IF NOT EXISTS departments (
        id   INT AUTO_INCREMENT PRIMARY KEY,
        name JSON NOT NULL,
        code VARCHAR(20) UNIQUE
    ) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci");

    $pass       = password_hash('1234567890k', PASSWORD_BCRYPT);
    $admin_name = json_encode(['en' => 'Administrator', 'ku' => 'بەڕێوەبەر']);
    $stmt = $db->prepare("INSERT IGNORE INTO users (id, name, email, password, role, department) VALUES (1, ?, ?, ?, 'admin', 'Quality Assurance')");
    $stmt->execute([$admin_name, 'admin@chu.edu.iq', $pass]);

    // Added comprehensive Charmo University colleges and departments
    $depts = [
        ['en' => 'Computer Science (College of Applied Sciences)',    'ku' => 'زانستی کۆمپیوتەر',              'code' => 'COMP'],
        ['en' => 'Chemistry (College of Applied Sciences)',           'ku' => 'کیمیا',                       'code' => 'CHEM'],
        ['en' => 'Physics (College of Applied Sciences)',             'ku' => 'فیزیا',                       'code' => 'PHYS'],
        ['en' => 'Medical Laboratory Sciences',                       'ku' => 'شیکاری نەخۆشییەکان',            'code' => 'MLS'],
        ['en' => 'English (College of Education)',                    'ku' => 'ئینگلیزی (پەروەردە)',           'code' => 'ENGL'],
        ['en' => 'Kurdish (College of Education)',                    'ku' => 'کوردی (پەروەردە)',              'code' => 'KURD'],
        ['en' => 'Arabic (College of Education)',                     'ku' => 'عەرەبی (پەروەردە)',             'code' => 'ARAB'],
        ['en' => 'General Psychology (College of Education)',         'ku' => 'دەروونزانی گشتی',               'code' => 'PSYC'],
        ['en' => 'Special Education (College of Education)',          'ku' => 'پەروەردەی تایبەت',              'code' => 'SPED'],
        ['en' => 'Business Administration',                           'ku' => 'کارگێڕی کار',                   'code' => 'BUSI'],
        ['en' => 'Accounting',                                        'ku' => 'ژمێریاری',                    'code' => 'ACCT'],
        ['en' => 'Civil Engineering (College of Engineering)',        'ku' => 'ئەندازیاری شارستانی',            'code' => 'CENG'],
        ['en' => 'Oil and Gas Engineering (College of Engineering)',  'ku' => 'ئەندازیاری نەوت و گاز',          'code' => 'OENG'],
    ];
    $dStmt = $db->prepare("INSERT IGNORE INTO departments (name, code) VALUES (?, ?)");
    foreach ($depts as $dept) {
        $dStmt->execute([json_encode(['en' => $dept['en'], 'ku' => $dept['ku']]), $dept['code']]);
    }
}

// ──────────────────────────────────────────────────────────────
// 3. SECURITY HELPERS
// ──────────────────────────────────────────────────────────────
function csrfToken(): string {
    if (empty($_SESSION['csrf_token'])) {
        $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    }
    return $_SESSION['csrf_token'];
}

function verifyCsrf(): bool {
    $token = $_POST['csrf_token'] ?? '';
    return hash_equals($_SESSION['csrf_token'] ?? '', $token);
}

function csrfField(): string {
    return '<input type="hidden" name="csrf_token" value="' . htmlspecialchars(csrfToken(), ENT_QUOTES) . '">';
}

function e(string $str): string {
    return htmlspecialchars($str, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}

// ──────────────────────────────────────────────────────────────
// 4. AUTH & USER HELPERS
// ──────────────────────────────────────────────────────────────
function isLoggedIn(): bool { return isset($_SESSION['user_id']); }
function isAdmin(): bool    { return ($_SESSION['role'] ?? '') === 'admin'; }

function requireLogin(): void {
    if (!isLoggedIn()) {
        header('Location: ?page=login');
        exit;
    }
}

function requireAdmin(): void {
    requireLogin();
    if (!isAdmin()) {
        header('Location: ?page=dashboard');
        exit;
    }
}

function getCurrentUser(): array {
    return [
        'id'          => $_SESSION['user_id']    ?? null,
        'name'        => $_SESSION['user_name']  ?? '',
        'email'       => $_SESSION['user_email'] ?? '',
        'role'        => $_SESSION['role']        ?? '',
        'department'  => $_SESSION['department']  ?? '',
        'semester'    => (int)($_SESSION['semester'] ?? 1),
    ];
}

// ──────────────────────────────────────────────────────────────
// 5. DATA HELPERS
// ──────────────────────────────────────────────────────────────
function getMultilingual(?string $jsonData, ?string $lang = null): string {
    global $current_lang;
    $lang = $lang ?? $current_lang;
    if ($jsonData === null || $jsonData === '') return '';
    $data = json_decode($jsonData, true);
    if (!is_array($data)) return $jsonData;
    return $data[$lang] ?? $data['en'] ?? (string)reset($data);
}

function setMultilingual(string $en, string $ku): string {
    return json_encode(['en' => $en, 'ku' => $ku], JSON_UNESCAPED_UNICODE);
}

function calculateAverageRating(PDO $db, int $evaluation_id, ?int $question_id = null): float {
    if ($question_id !== null) {
        $stmt = $db->prepare("SELECT AVG(a.rating_value) FROM answers a JOIN questions q ON a.question_id=q.id WHERE q.evaluation_id=? AND q.id=? AND q.type='rating'");
        $stmt->execute([$evaluation_id, $question_id]);
    } else {
        $stmt = $db->prepare("SELECT AVG(a.rating_value) FROM answers a JOIN questions q ON a.question_id=q.id WHERE q.evaluation_id=? AND q.type='rating'");
        $stmt->execute([$evaluation_id]);
    }
    return round((float)$stmt->fetchColumn(), 2);
}

function getResponseDistribution(PDO $db, int $question_id): array {
    $stmt = $db->prepare("SELECT rating_value, COUNT(*) as cnt FROM answers WHERE question_id=? AND rating_value IS NOT NULL GROUP BY rating_value ORDER BY rating_value");
    $stmt->execute([$question_id]);
    $dist = [1 => 0, 2 => 0, 3 => 0, 4 => 0, 5 => 0];
    foreach ($stmt->fetchAll() as $row) {
        $v = (int)$row['rating_value'];
        if ($v >= 1 && $v <= 5) $dist[$v] = (int)$row['cnt'];
    }
    return $dist;
}

function isEvalExpired(array $eval): bool {
    return !empty($eval['deadline']) && strtotime($eval['deadline']) < mktime(0, 0, 0);
}

// ──────────────────────────────────────────────────────────────
// 6. BOOTSTRAP DB & ROUTING
// ──────────────────────────────────────────────────────────────
$db      = getDB();
$page    = $_GET['page'] ?? (isLoggedIn() ? 'dashboard' : 'login');
$error   = '';
$success = '';

if (isset($_SESSION['flash'])) {
    [$flashType, $flashMsg] = $_SESSION['flash'];
    if ($flashType === 'success') $success = $flashMsg;
    else                          $error   = $flashMsg;
    unset($_SESSION['flash']);
}

function flash(string $type, string $msg): void {
    $_SESSION['flash'] = [$type, $msg];
}

// ──────────────────────────────────────────────────────────────
// 7. ACTION HANDLERS
// ──────────────────────────────────────────────────────────────

if ($page === 'logout') {
    session_destroy();
    header('Location: ?page=login');
    exit;
}

if ($page === 'login' && $_SERVER['REQUEST_METHOD'] === 'POST') {
    $email    = trim($_POST['email']    ?? '');
    $password =      $_POST['password'] ?? '';

    $stmt = $db->prepare("SELECT * FROM users WHERE email=?");
    $stmt->execute([$email]);
    $user = $stmt->fetch();

    if ($user) {
        if ($user['role'] === 'admin') {
            session_regenerate_id(true);
            $uname = json_decode($user['name'], true);
            $_SESSION['user_id']    = $user['id'];
            $_SESSION['user_name']  = $uname[$current_lang] ?? $uname['en'] ?? 'User';
            $_SESSION['user_email'] = $user['email'];
            $_SESSION['role']       = $user['role'];
            $_SESSION['department'] = $user['department'];
            $_SESSION['semester']   = $user['semester'] ?? 1;
            header('Location: ?page=dashboard');
            exit;
        } elseif (password_verify($password, $user['password'])) {
            session_regenerate_id(true);
            $uname = json_decode($user['name'], true);
            $_SESSION['user_id']    = $user['id'];
            $_SESSION['user_name']  = $uname[$current_lang] ?? $uname['en'] ?? 'User';
            $_SESSION['user_email'] = $user['email'];
            $_SESSION['role']       = $user['role'];
            $_SESSION['department'] = $user['department'];
            $_SESSION['semester']   = $user['semester'] ?? 1;
            header('Location: ?page=dashboard');
            exit;
        }
    }
    $error = __('Invalid email or password.');
}

if ($page === 'register' && $_SERVER['REQUEST_METHOD'] === 'POST') {
    $name_en       = trim($_POST['name_en']       ?? '');
    $name_ku       = trim($_POST['name_ku']       ?? '');
    $email         = trim($_POST['email']          ?? '');
    $pass          =      $_POST['password']       ?? '';
    $dept          = trim($_POST['department']     ?? '');
    $student_id    = trim($_POST['student_id']     ?? '');
    $academic_year = trim($_POST['academic_year']  ?? date('Y'));
    $semester      = max(1, min(8, (int)($_POST['semester'] ?? 1)));
    $name_json     = setMultilingual($name_en, $name_ku);

    // NEW: Validate email domain for student registration
    if (!preg_match('/@chu\.edu\.iq$/i', $email)) {
        $error = __('email_domain_invalid');
    } elseif (strlen($pass) < 6) {
        $error = __('Password must be at least 6 characters.');
    } else {
        try {
            $stmt = $db->prepare("INSERT INTO users (name,email,password,role,department,student_id,academic_year,semester) VALUES (?,?,?,'student',?,?,?,?)");
            $stmt->execute([$name_json, $email, password_hash($pass, PASSWORD_BCRYPT), $dept, $student_id, $academic_year, $semester]);
            session_regenerate_id(true);
            $_SESSION['user_id']    = $db->lastInsertId();
            $_SESSION['user_name']  = $name_en ?: $name_ku;
            $_SESSION['user_email'] = $email;
            $_SESSION['role']       = 'student';
            $_SESSION['department'] = $dept;
            $_SESSION['semester']   = $semester;
            header('Location: ?page=dashboard');
            exit;
        } catch (PDOException $e) {
            $error = __('Email already registered.');
        }
    }
}

if ($page === 'create_evaluation' && $_SERVER['REQUEST_METHOD'] === 'POST') {
    requireAdmin();
    if (!verifyCsrf()) { $error = __('csrf_error'); goto renderPage; }

    $title_en      = trim($_POST['title_en']       ?? '');
    $title_ku      = trim($_POST['title_ku']       ?? '');
    $desc_en       = trim($_POST['description_en'] ?? '');
    $desc_ku       = trim($_POST['description_ku'] ?? '');
    $academic_year =      $_POST['academic_year']  ?? date('Y');
    $semester      = max(1, min(8, (int)($_POST['semester'] ?? 1)));
    $deadline      = !empty($_POST['deadline']) ? $_POST['deadline'] : null;
    $questions_raw =      $_POST['questions_json'] ?? '[]';

    if ($deadline && !preg_match('/^\d{4}-\d{2}-\d{2}$/', $deadline)) {
        $error = __('Invalid semester or deadline.');
        goto renderPage;
    }

    if ($title_en && $title_ku) {
        $db->beginTransaction();
        try {
            $title_json = setMultilingual($title_en, $title_ku);
            $desc_json  = setMultilingual($desc_en,  $desc_ku);

            $stmt = $db->prepare("INSERT INTO evaluations (title,description,academic_year,semester,status,created_by,deadline) VALUES (?,?,?,?,'active',?,?)");
            $stmt->execute([$title_json, $desc_json, $academic_year, $semester, $_SESSION['user_id'], $deadline]);
            $evaluationId = (int)$db->lastInsertId();

            $questions = json_decode($questions_raw, true) ?? [];
            $qStmt = $db->prepare("INSERT INTO questions (evaluation_id,text,type,options,is_required,question_order,category) VALUES (?,?,?,?,?,?,?)");

            foreach ($questions as $i => $q) {
                $text_json    = setMultilingual($q['text_en'] ?? '', $q['text_ku'] ?? '');
                $options_json = null;
                if (!empty($q['options']) && is_array($q['options'])) {
                    $opts = [];
                    foreach ($q['options'] as $opt) {
                        $opts[] = ['en' => (string)($opt['en'] ?? ''), 'ku' => (string)($opt['ku'] ?? '')];
                    }
                    $options_json = json_encode($opts, JSON_UNESCAPED_UNICODE);
                }
                $qStmt->execute([
                    $evaluationId,
                    $text_json,
                    in_array($q['type'] ?? '', ['rating','choice','text']) ? $q['type'] : 'text',
                    $options_json,
                    !empty($q['required']) ? 1 : 0,
                    $i,
                    preg_replace('/[^a-z0-9_]/', '', $q['category'] ?? 'general'),
                ]);
            }

            $db->commit();
            flash('success', __('Evaluation created successfully'));
            header('Location: ?page=evaluations');
            exit;
        } catch (Exception $e) {
            $db->rollBack();
            $error = __('Failed to create evaluation');
        }
    } else {
        $error = 'Please provide both English and Kurdish titles.';
    }
}

if ($page === 'submit_response' && $_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['evaluation_id'])) {
    requireLogin();
    if (!verifyCsrf()) { flash('error', __('csrf_error')); header('Location: ?page=evaluations'); exit; }

    $evaluation_id = (int)$_POST['evaluation_id'];
    $user          = getCurrentUser();

    $check = $db->prepare("SELECT id FROM responses WHERE evaluation_id=? AND user_id=?");
    $check->execute([$evaluation_id, $user['id']]);
    if ($check->fetch()) {
        flash('success', __('You have already submitted this evaluation'));
        header('Location: ?page=results&id=' . $evaluation_id);
        exit;
    }

    $evalChk = $db->prepare("SELECT id, status, deadline FROM evaluations WHERE id=?");
    $evalChk->execute([$evaluation_id]);
    $evalRow = $evalChk->fetch();
    if (!$evalRow || $evalRow['status'] !== 'active' || isEvalExpired($evalRow)) {
        flash('error', __('no_evaluations'));
        header('Location: ?page=evaluations');
        exit;
    }

    $db->beginTransaction();
    try {
        $stmt = $db->prepare("INSERT INTO responses (evaluation_id,user_id,department,academic_year,semester) VALUES (?,?,?,?,?)");
        $stmt->execute([$evaluation_id, $user['id'], $user['department'], date('Y'), $user['semester']]);
        $response_id = (int)$db->lastInsertId();

        $questions = $db->prepare("SELECT * FROM questions WHERE evaluation_id=? ORDER BY question_order");
        $questions->execute([$evaluation_id]);

        $answerStmt = $db->prepare("INSERT INTO answers (response_id,question_id,answer,rating_value) VALUES (?,?,?,?)");
        while ($q = $questions->fetch()) {
            $qid    = (int)$q['id'];
            $raw    = $_POST['q_' . $qid] ?? '';
            if ($q['type'] === 'rating') {
                $val = (int)$raw;
                if ($val >= 1 && $val <= 5) {
                    $answerStmt->execute([$response_id, $qid, null, $val]);
                }
            } elseif (is_array($raw)) {
                $answerStmt->execute([$response_id, $qid, implode(', ', array_map('strval', $raw)), null]);
            } elseif ($raw !== '') {
                $answerStmt->execute([$response_id, $qid, (string)$raw, null]);
            }
        }

        $db->commit();
        flash('success', __('Evaluation submitted successfully'));
        header('Location: ?page=results&id=' . $evaluation_id);
        exit;
    } catch (Exception $e) {
        $db->rollBack();
        $error = __('Error submitting evaluation');
    }
}

if ($page === 'evaluations' && ($_GET['action'] ?? '') === 'toggle' && isset($_GET['id']) && isAdmin()) {
    $id = (int)$_GET['id'];
    $stmt = $db->prepare("UPDATE evaluations SET status=IF(status='active','closed','active') WHERE id=?");
    $stmt->execute([$id]);
    flash('success', __('Status updated'));
    header('Location: ?page=evaluations');
    exit;
}

if ($page === 'evaluations' && ($_GET['action'] ?? '') === 'delete' && isset($_GET['id']) && isAdmin()) {
    if (!isset($_GET['confirm']) || $_GET['confirm'] !== '1') {
        $id = (int)$_GET['id'];
        echo '<script>if(confirm(' . json_encode(__('confirm_delete')) . ')){location.href="?page=evaluations&action=delete&id=' . $id . '&confirm=1"}else{history.back()}</script>';
        exit;
    }
    $id = (int)$_GET['id'];
    $stmt = $db->prepare("DELETE FROM evaluations WHERE id=?");
    $stmt->execute([$id]);
    flash('success', __('Evaluation deleted'));
    header('Location: ?page=evaluations');
    exit;
}

if ($page === 'export_results' && isset($_GET['id'])) {
    requireAdmin();
    $evaluation_id = (int)$_GET['id'];
    $eval = $db->prepare("SELECT * FROM evaluations WHERE id=?");
    $eval->execute([$evaluation_id]);
    $evaluation = $eval->fetch();
    if (!$evaluation) { header('Location: ?page=results'); exit; }

    $title = getMultilingual($evaluation['title']);
    $stmt  = $db->prepare("
        SELECT r.id as response_id, r.submitted_at, u.department, u.student_id, u.semester,
               q.id as question_id, q.text as question_text, q.type,
               a.answer, a.rating_value
        FROM responses r
        LEFT JOIN users u ON r.user_id=u.id
        JOIN answers a ON r.id=a.response_id
        JOIN questions q ON a.question_id=q.id
        WHERE r.evaluation_id=?
        ORDER BY r.submitted_at, q.question_order
    ");
    $stmt->execute([$evaluation_id]);
    $rows = $stmt->fetchAll();

    $safe_title = preg_replace('/[^a-z0-9]/i', '_', $title);
    header('Content-Type: text/csv; charset=utf-8');
    header('Content-Disposition: attachment; filename="' . $safe_title . '_results.csv"');
    $out = fopen('php://output', 'w');
    fprintf($out, "\xEF\xBB\xBF");
    fputcsv($out, ['Response ID','Date','Department','Student ID','Semester','Question','Type','Answer','Rating']);
    foreach ($rows as $row) {
        fputcsv($out, [
            $row['response_id'], $row['submitted_at'], $row['department'],
            $row['student_id'], $row['semester'],
            getMultilingual($row['question_text']),
            $row['type'],
            $row['rating_value'] ?? $row['answer'],
            $row['rating_value'],
        ]);
    }
    fclose($out);
    exit;
}

renderPage:

$isRtl = ($current_lang === 'ku');
?>
<!DOCTYPE html>
<html lang="<?= e($current_lang) ?>" dir="<?= $isRtl ? 'rtl' : 'ltr' ?>">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Charmo University – Academic QA</title>
    <script>
        (function() {
            var storedTheme = localStorage.getItem('theme');
            var systemDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
            var initialTheme = storedTheme || (systemDark ? 'dark' : 'light');
            document.documentElement.setAttribute('data-theme', initialTheme);
        })();
    </script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Arabic:wght@400;500;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
    <style>
        :root {
            /* Base constants */
            --primary:       #1a4b8c;
            --primary-dark:  #0d2b4f;
            --primary-light: #e8f0fb;
            --secondary:     #c7a234;
            --success:       #198754;
            --danger:        #dc3545;
            --warning:       #ffc107;
            --info:          #0dcaf0;
            --radius:        10px;
            --radius-sm:     6px;
            --transition:    .2s ease;
            --nav-h:         60px;

            /* Light Theme Context Variables */
            --bg-body:          #f0f2f5;
            --bg-card:          #ffffff;
            --text-main:        #212529;
            --text-muted:       #6c757d;
            --border-color:     #dee2e6;
            --nav-bg:           var(--primary);
            --nav-text:         #ffffff;
            --input-bg:         #ffffff;
            --input-text:       #212529;
            --table-hover:      #fafbff;
            --shadow:           0 2px 8px rgba(0,0,0,0.08);
            --shadow-md:        0 4px 16px rgba(0,0,0,0.12);
            --auth-form-bg:     #f8f9fa;
            --auth-brand-text:  #ffffff;
            --btn-outline-bg:   transparent;
            --btn-outline-text: var(--text-main);
            --btn-outline-border: var(--border-color);
            --btn-outline-hover-bg: #f8f9fa;
        }

        [data-theme="dark"] {
            /* DeepSeek-inspired Dark Theme Variables */
            --primary:          #3b82f6; 
            --primary-dark:     #2563eb;
            --primary-light:    rgba(59, 130, 246, 0.15);
            --bg-body:          #0d0f12; 
            --bg-card:          #16191f; 
            --text-main:        #e5e7eb;
            --text-muted:       #9ca3af;
            --border-color:     #2d323b;
            --nav-bg:           #16191f;
            --nav-text:         #e5e7eb;
            --input-bg:         #0d0f12;
            --input-text:       #e5e7eb;
            --table-hover:      #1f242d;
            --shadow:           0 4px 12px rgba(0,0,0,0.5);
            --shadow-md:        0 8px 24px rgba(0,0,0,0.7);
            --auth-form-bg:     #0d0f12;
            --auth-brand-text:  #e5e7eb;
            --btn-outline-bg:   transparent;
            --btn-outline-text: #e5e7eb;
            --btn-outline-border: #4b5563;
            --btn-outline-hover-bg: #1f242d;
            --danger:           #ef4444;
            --success:          #10b981;
            --warning:          #f59e0b;
        }

        *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
        html { scroll-behavior: smooth; }
        body {
            font-family: <?= $isRtl ? '"Noto Sans Arabic",' : '' ?> 'Inter', system-ui, sans-serif;
            background: var(--bg-body);
            color: var(--text-main);
            line-height: 1.6;
            min-height: 100vh;
            transition: background var(--transition), color var(--transition);
        }

        /* Dynamic Animated Gradient Line at the Top */
        body::before {
            content: "";
            position: fixed;
            top: 0; left: 0; right: 0;
            height: 4px;
            z-index: 1000;
            background: linear-gradient(-45deg, #198754, #fd7e14, #dc3545, #20c997);
            background-size: 400% 400%;
            animation: dynamicGradientAnim 15s ease infinite;
        }

        /* Reusable dynamic gradient animation class */
        .dynamic-gradient-bg {
            background: linear-gradient(-45deg, #198754, #fd7e14, #dc3545, #20c997);
            background-size: 400% 400%;
            animation: dynamicGradientAnim 15s ease infinite;
        }

        @keyframes dynamicGradientAnim {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .language-selector { display: flex; gap: 6px; }
        .lang-btn {
            padding: 4px 12px; border-radius: 20px; font-size: .78rem; font-weight: 600;
            text-decoration: none; background: rgba(150,150,150,.2); color: var(--text-main);
            border: 1px solid var(--border-color); transition: all var(--transition);
            cursor: pointer; display: flex; align-items: center; justify-content: center;
        }
        .lang-btn:hover, .lang-btn.active {
            background: var(--secondary); border-color: var(--secondary); color: #fff;
        }
        .lang-btn:active { transform: scale(0.95); }
        
        .auth-brand .lang-btn {
            color: #fff; border-color: rgba(255,255,255,0.3); background: rgba(255,255,255,0.15);
        }
        .auth-brand .lang-btn:hover, .auth-brand .lang-btn.active { background: var(--secondary); border-color: var(--secondary); }

        .navbar {
            background: var(--nav-bg);
            color: var(--nav-text);
            height: var(--nav-h);
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 1.5rem;
            position: sticky; top: 0; z-index: 200;
            box-shadow: 0 2px 12px rgba(0,0,0,.15);
            border-bottom: 1px solid var(--border-color);
            transition: background var(--transition), border-color var(--transition);
        }
        .navbar-brand {
            display: flex; align-items: center; gap: 10px;
            font-size: 1.05rem; font-weight: 700; white-space: nowrap;
            color: inherit; text-decoration: none; transition: transform var(--transition);
        }
        .navbar-brand:active { transform: scale(0.97); }
        .navbar-brand .logo { font-size: 1.4rem; }
        
        .navbar-links { display: flex; align-items: center; gap: 4px; flex-wrap: wrap; }
        .navbar-links a, .navbar-links button {
            color: rgba(255,255,255,.85); text-decoration: none; background: transparent; border: none;
            padding: 6px 12px; border-radius: var(--radius-sm); font-size: .9rem; font-family: inherit;
            cursor: pointer; transition: all var(--transition);
        }
        [data-theme="dark"] .navbar-links a, [data-theme="dark"] .navbar-links button { color: var(--text-muted); }
        [data-theme="dark"] .navbar-links a:hover, [data-theme="dark"] .navbar-links button:hover { color: var(--text-main); background: rgba(255,255,255,.05); }
        [data-theme="dark"] .navbar-links a.active { color: var(--text-main); background: rgba(255,255,255,.1); }

        .navbar-links a:hover, .navbar-links button:hover { background: rgba(255,255,255,.1); color: #fff; }
        .navbar-links a:active, .navbar-links button:active { transform: scale(0.95); }
        .navbar-links a.active { background: rgba(255,255,255,.18); color: #fff; font-weight: 600; }
        .navbar-links a.logout { color: #ffa0a0; }
        .navbar-links a.logout:hover { background: rgba(220,53,69,.25); color: #ff6b6b; }

        .nav-toggle { display: none; background: none; border: none; color: var(--nav-text); font-size: 1.4rem; cursor: pointer; padding: 4px; }
        @media (max-width: 768px) {
            .nav-toggle { display: block; }
            .navbar-links {
                display: none; flex-direction: column; position: absolute;
                top: var(--nav-h); left: 0; right: 0; background: var(--nav-bg);
                padding: 1rem; gap: 4px; box-shadow: var(--shadow-md);
            }
            .navbar-links.open { display: flex; }
            .navbar-links a, .navbar-links button { padding: 10px 16px; width: 100%; text-align: left; }
        }

        .container { max-width: 1200px; margin: 2rem auto; padding: 0 1.5rem; }
        .page-header {
            display: flex; justify-content: space-between; align-items: flex-start;
            margin-bottom: 1.75rem; flex-wrap: wrap; gap: 1rem;
        }
        .page-header h1 { font-size: 1.75rem; color: var(--primary); font-weight: 700; }
        .page-header .subtitle { color: var(--text-muted); font-size: .9rem; margin-top: 2px; }

        .card {
            background: var(--bg-card); border-radius: var(--radius);
            padding: 1.5rem; box-shadow: var(--shadow); margin-bottom: 1.5rem;
            border: 1px solid var(--border-color);
            transition: background var(--transition), box-shadow var(--transition), border-color var(--transition);
        }
        .card:hover { box-shadow: var(--shadow-md); }
        .card-title {
            font-size: 1.1rem; font-weight: 600; margin-bottom: 1.1rem;
            color: var(--primary); padding-bottom: .6rem;
            border-bottom: 2px solid var(--border-color);
        }

        .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 1rem; margin-bottom: 1.75rem; }
        .stat-card {
            background: var(--bg-card); border-radius: var(--radius); padding: 1.4rem 1.2rem;
            text-align: center; box-shadow: var(--shadow); border-top: 4px solid var(--primary);
            border-left: 1px solid var(--border-color); border-right: 1px solid var(--border-color); border-bottom: 1px solid var(--border-color);
            transition: transform var(--transition), background var(--transition), border-color var(--transition);
        }
        .stat-card:hover { transform: translateY(-2px); }
        .stat-card.green  { border-top-color: var(--success); }
        .stat-card.gold   { border-top-color: var(--secondary); }
        .stat-card.teal   { border-top-color: #20c997; }
        .stat-value { font-size: 2.2rem; font-weight: 700; color: var(--primary); line-height: 1; }
        .stat-card.green  .stat-value { color: var(--success); }
        .stat-card.gold   .stat-value { color: var(--secondary); }
        .stat-card.teal   .stat-value { color: #20c997; }
        .stat-label { color: var(--text-muted); font-size: .82rem; margin-top: 6px; font-weight: 500; }
        .stat-icon  { font-size: 1.6rem; margin-bottom: 6px; }

        .form-group { margin-bottom: 1.1rem; }
        .form-group label { display: block; margin-bottom: .4rem; font-weight: 500; font-size: .9rem; color: var(--text-main); }
        .form-control {
            width: 100%; padding: .65rem .9rem; border: 1px solid var(--border-color);
            border-radius: var(--radius-sm); font-size: .95rem; font-family: inherit;
            color: var(--input-text); transition: border-color var(--transition), box-shadow var(--transition);
            background: var(--input-bg);
        }
        .form-control:focus { outline: none; border-color: var(--primary); box-shadow: 0 0 0 4px var(--primary-light); }
        textarea.form-control { resize: vertical; }

        .btn {
            display: inline-flex; align-items: center; justify-content: center; gap: 6px;
            padding: .6rem 1.2rem; border: none; border-radius: var(--radius-sm);
            font-size: .9rem; font-weight: 600; cursor: pointer;
            text-decoration: none; transition: all var(--transition); white-space: nowrap;
            font-family: inherit; line-height: 1.4;
        }
        .btn:active { transform: scale(0.96); }
        .btn:disabled { opacity: .55; cursor: not-allowed; }
        .btn-primary  { background: var(--primary); color: #fff; }
        .btn-primary:hover  { background: var(--primary-dark); color: #fff; box-shadow: 0 4px 12px var(--primary-light); }
        .btn-secondary{ background: var(--secondary); color: #fff; }
        .btn-secondary:hover { background: #a8872a; color: #fff; }
        .btn-success  { background: var(--success); color: #fff; }
        .btn-success:hover  { background: #146c43; color: #fff; }
        .btn-danger   { background: var(--danger);  color: #fff; }
        .btn-danger:hover   { background: #b02a37; color: #fff; }
        .btn-outline  { background: var(--btn-outline-bg); border: 1.5px solid var(--btn-outline-border); color: var(--btn-outline-text); }
        .btn-outline:hover  { background: var(--btn-outline-hover-bg); border-color: var(--text-muted); }
        .btn-sm  { padding: .35rem .8rem; font-size: .82rem; }
        .btn-lg  { padding: .85rem 1.8rem; font-size: 1rem; }
        .w-full  { width: 100%; }

        .grid-2 { display: grid; grid-template-columns: 1fr 1fr;                         gap: 1.5rem; }
        .grid-3 { display: grid; grid-template-columns: repeat(auto-fill,minmax(300px,1fr)); gap: 1.5rem; }
        @media (max-width: 640px) { .grid-2, .grid-3 { grid-template-columns: 1fr; } }

        .table-wrap { overflow-x: auto; border-radius: var(--radius); }
        .table { width: 100%; border-collapse: collapse; font-size: .9rem; }
        .table th { background: var(--primary-light); color: var(--primary); font-weight: 600; padding: .7rem 1rem; text-align: <?= $isRtl ? 'right' : 'left' ?>; white-space: nowrap; }
        .table td { padding: .65rem 1rem; border-bottom: 1px solid var(--border-color); vertical-align: middle; text-align: <?= $isRtl ? 'right' : 'left' ?>; }
        .table tbody tr:hover { background: var(--table-hover); }
        .table tbody tr:last-child td { border-bottom: none; }

        .badge { display: inline-block; padding: .22rem .7rem; border-radius: 999px; font-size: .74rem; font-weight: 700; }
        .badge-success { background: #d1e7dd; color: #0a5e34; }
        .badge-warning { background: #fff3cd; color: #7a5800; }
        .badge-danger  { background: #f8d7da; color: #842029; }
        .badge-info    { background: #cff4fc; color: #055160; }
        .badge-secondary{ background: var(--border-color); color: var(--text-main); }
        .badge-primary { background: var(--primary-light); color: var(--primary); }

        [data-theme="dark"] .badge-success { background: rgba(16, 185, 129, 0.2); color: #34d399; }
        [data-theme="dark"] .badge-warning { background: rgba(245, 158, 11, 0.2); color: #fbbf24; }
        [data-theme="dark"] .badge-danger  { background: rgba(239, 68, 68, 0.2); color: #f87171; }
        [data-theme="dark"] .badge-info    { background: rgba(14, 165, 233, 0.2); color: #38bdf8; }

        .alert { padding: .9rem 1.1rem; border-radius: var(--radius-sm); margin-bottom: 1.2rem; font-size: .9rem; display: flex; align-items: flex-start; gap: .6rem; }
        .alert-success { background: #d1e7dd; color: #0a5e34; border: 1px solid #a3cfbb; }
        .alert-danger  { background: #f8d7da; color: #842029; border: 1px solid #f1aeb5; }
        .alert-info    { background: #cff4fc; color: #055160; border: 1px solid #9eeaf9; }
        [data-theme="dark"] .alert-success { background: rgba(16, 185, 129, 0.1); color: #34d399; border-color: rgba(16, 185, 129, 0.3); }
        [data-theme="dark"] .alert-danger  { background: rgba(239, 68, 68, 0.1); color: #f87171; border-color: rgba(239, 68, 68, 0.3); }

        .progress { height: 18px; background: var(--border-color); border-radius: 9px; overflow: hidden; }
        .progress-bar { height: 100%; background: linear-gradient(90deg, var(--primary), var(--primary-dark)); border-radius: 9px; display: flex; align-items: center; justify-content: center; color: #fff; font-size: .7rem; font-weight: 700; transition: width .6s ease; min-width: 0; }

        .lang-tabs { display: flex; gap: 3px; margin-bottom: 1rem; border-bottom: 2px solid var(--border-color); }
        .lang-tab  { padding: .45rem 1rem; border: none; background: none; cursor: pointer; font-weight: 600; color: var(--text-muted); font-size: .85rem; border-bottom: 2px solid transparent; margin-bottom: -2px; transition: all var(--transition); }
        .lang-tab.active { color: var(--primary); border-bottom-color: var(--primary); }
        .lang-content { display: none; }
        .lang-content.active { display: block; }

        .question-item { border: 1px solid var(--border-color); border-radius: var(--radius); padding: 1rem; margin-bottom: .8rem; background: var(--bg-card); transition: border-color var(--transition); }
        .question-item:hover { border-color: var(--text-muted); }
        .question-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: .8rem; }
        .options-container { margin-top: .8rem; padding: .9rem; background: var(--table-hover); border-radius: var(--radius-sm); border: 1px solid var(--border-color); }
        .option-row { display: grid; grid-template-columns: 1fr 1fr auto; gap: .5rem; margin-bottom: .4rem; align-items: center; }

        .rating-group { display: flex; gap: .6rem; flex-wrap: wrap; margin-top: .3rem; }
        .rating-option { position: relative; }
        .rating-option input[type=radio] { position: absolute; opacity: 0; width: 0; }
        .rating-option label {
            display: flex; flex-direction: column; align-items: center; cursor: pointer;
            padding: .5rem .8rem; border-radius: var(--radius-sm); border: 1px solid var(--border-color);
            transition: all var(--transition); font-size: .85rem; font-weight: 600; gap: 2px; min-width: 52px;
            color: var(--text-muted); background: var(--bg-card);
        }
        .rating-option label .star { font-size: 1.2rem; line-height: 1; }
        .rating-option input:checked + label { background: var(--primary); border-color: var(--primary); color: #fff; }
        .rating-option label:hover { border-color: var(--primary); color: var(--primary); background: var(--primary-light); }
        .rating-option input:checked + label:hover { background: var(--primary); color: #fff; }

        /* Charmo Info Drawer Styles */
        .drawer-overlay {
            position: fixed; top: 0; left: 0; width: 100vw; height: 100vh;
            background: rgba(0,0,0,0.5); z-index: 9998; opacity: 0; visibility: hidden;
            transition: opacity 0.3s ease, visibility 0.3s ease;
        }
        .drawer-overlay.open { opacity: 1; visibility: visible; }
        
        .drawer {
            position: fixed; top: 0; right: -420px; width: 100%; max-width: 400px; height: 100vh;
            background: var(--bg-card); box-shadow: -4px 0 24px rgba(0,0,0,0.15);
            z-index: 9999; padding: 2rem; overflow-y: auto; transition: right 0.4s cubic-bezier(0.16, 1, 0.3, 1);
            color: var(--text-main); border-left: 1px solid var(--border-color);
        }
        [dir="rtl"] .drawer { right: auto; left: -420px; border-left: none; border-right: 1px solid var(--border-color); transition: left 0.4s cubic-bezier(0.16, 1, 0.3, 1); box-shadow: 4px 0 24px rgba(0,0,0,0.15); }
        .drawer.open { right: 0; }
        [dir="rtl"] .drawer.open { left: 0; }
        
        .drawer-close {
            position: absolute; top: 1.5rem; right: 1.5rem; background: transparent; border: none;
            font-size: 1.8rem; cursor: pointer; color: var(--text-muted); line-height: 1;
            transition: color var(--transition);
        }
        [dir="rtl"] .drawer-close { right: auto; left: 1.5rem; }
        .drawer-close:hover { color: var(--danger); }
        
        .drawer h2 { color: var(--primary); margin-bottom: 1rem; font-size: 1.5rem; padding-right: 2rem; }
        [dir="rtl"] .drawer h2 { padding-right: 0; padding-left: 2rem; }
        .drawer h3 { margin: 1.5rem 0 0.8rem 0; font-size: 1.1rem; color: var(--text-main); }
        .drawer p { font-size: 0.95rem; color: var(--text-muted); margin-bottom: 0.5rem; line-height: 1.6; }
        .drawer-map { width: 100%; height: 200px; border-radius: var(--radius); border: 1px solid var(--border-color); margin-top: 1rem; }
        
        .social-links { list-style: none; padding: 0; margin: 0; }
        .social-links li { margin-bottom: 0.5rem; }
        .social-links a { 
            display: flex; align-items: center; gap: 8px; color: var(--text-main); 
            text-decoration: none; padding: 0.5rem; border-radius: var(--radius-sm);
            transition: background var(--transition), color var(--transition); border: 1px solid transparent;
        }
        .social-links a:hover { background: var(--table-hover); color: var(--primary); border-color: var(--border-color); }

        .auth-wrap { display: flex; min-height: 100vh; }
        .auth-brand {
            flex: 0 0 42%; color: var(--auth-brand-text); padding: 3rem; display: flex; flex-direction: column; justify-content: center;
        }
        .auth-brand h1 { font-size: 1.7rem; margin-bottom: .75rem; line-height: 1.3; color: #fff; }
        .auth-brand p  { opacity: .8; line-height: 1.7; color: #fff; }
        .auth-brand-footer { margin-top: auto; padding-top: 2rem; font-size: .82rem; opacity: .8; color: #fff;}
        .auth-form-panel { flex: 1; display: flex; align-items: center; justify-content: center; padding: 2rem; background: var(--auth-form-bg); }
        .auth-form-box { width: 100%; max-width: 440px; background: var(--bg-card); padding: 2.5rem; border-radius: var(--radius); box-shadow: var(--shadow-md); border: 1px solid var(--border-color); }
        @media (max-width: 768px) {
            .auth-wrap { flex-direction: column; }
            .auth-brand { flex: none; padding: 2rem; }
            .auth-brand h1 { font-size: 1.3rem; }
        }

        .eval-card { display: flex; flex-direction: column; height: 100%; }
        .eval-card .card-body { flex: 1; }
        .eval-card .card-footer { padding-top: 1rem; border-top: 1px solid var(--border-color); margin-top: .8rem; display: flex; gap: .5rem; flex-wrap: wrap; }

        .chart-container { position: relative; height: 220px; margin-top: 1rem; }

        .flex { display: flex; } .flex-wrap { flex-wrap: wrap; } .gap-1 { gap: .25rem; } .gap-2 { gap: .5rem; } .gap-3 { gap: .75rem; }
        .align-center { align-items: center; } .justify-between { justify-content: space-between; } .justify-end { justify-content: flex-end; }
        .text-center { text-align: center; } .text-muted { color: var(--text-muted); font-size: .88rem; }
        .text-small  { font-size: .82rem; }
        .mt-1 { margin-top: .25rem; } .mt-2 { margin-top: .5rem; } .mt-3 { margin-top: .75rem; } .mt-4 { margin-top: 1rem; } .mt-6 { margin-top: 1.5rem; }
        .mb-2 { margin-bottom: .5rem; } .mb-4 { margin-bottom: 1rem; }
        .p-4 { padding: 1rem; }
        .empty-state { text-align: center; padding: 3rem 1rem; color: var(--text-muted); }
        .empty-state .empty-icon { font-size: 3rem; margin-bottom: 1rem; }
        .divider { border: none; border-top: 1px solid var(--border-color); margin: 1.5rem 0; }
        .required-star { color: var(--danger); margin-inline-start: 2px; }

        .footer { background: var(--nav-bg); border-top: 1px solid var(--border-color); color: var(--text-muted); text-align: center; padding: 1.2rem; margin-top: 3rem; font-size: .85rem; }
        .footer span { color: var(--secondary); }
    </style>
</head>
<body>

<?php if (isLoggedIn()): ?>
<nav class="navbar">
    <a href="?page=dashboard" class="navbar-brand">
        <span class="logo">🎓</span>
        <span>Charmo Academic QA</span>
    </a>
    <div style="display:flex; gap: 10px; margin-inline-start: auto; margin-inline-end: 15px;">
        <?= languageSelector() ?>
        <button class="lang-btn toggle-theme-btn" aria-label="Toggle Theme" title="<?= __('toggle_theme') ?>">🌓</button>
    </div>
    <button class="nav-toggle" onclick="document.querySelector('.navbar-links').classList.toggle('open')" aria-label="Toggle menu">☰</button>
    <div class="navbar-links">
        <button onclick="toggleDrawer()">ℹ️ <?= __('about_charmo') ?></button>
        <a href="?page=dashboard"         class="<?= $page==='dashboard'                                  ? 'active':'' ?>"><?= __('dashboard') ?></a>
        <a href="?page=evaluations"       class="<?= in_array($page,['evaluations','view_evaluation'])    ? 'active':'' ?>"><?= __('evaluations') ?></a>
        <a href="?page=results"           class="<?= $page==='results'                                    ? 'active':'' ?>"><?= __('results') ?></a>
        <?php if (isAdmin()): ?>
        <a href="?page=create_evaluation" class="<?= $page==='create_evaluation'                          ? 'active':'' ?>">+ <?= __('create_evaluation') ?></a>
        <?php endif; ?>
        <a href="?page=logout" class="logout">← <?= __('logout') ?></a>
    </div>
</nav>
<?php endif; ?>

<div class="drawer-overlay" id="drawerOverlay" onclick="toggleDrawer()"></div>
<div class="drawer" id="infoDrawer">
    <button class="drawer-close" onclick="toggleDrawer()">×</button>
    <h2>🎓 Charmo University created by Kojin Jamal (Computer science 💻)</h2>
    
    <p><strong><?= __('established') ?>:</strong> 2014</p>
    <p><strong><?= __('location') ?>:</strong> Chamchamal, Sulaymaniyah Governorate, Kurdistan Region, Iraq</p>
    
    <div style="margin-top: 1rem;">
            </div>

    <iframe class="drawer-map" src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3235.393278972582!2d44.82110431525997!3d35.53239898022987!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x40003000570a2fbd%3A0xeab44eb3c0df9fb1!2sCharmo%20University!5e0!3m2!1sen!2siq!4v1700000000000!5m2!1sen!2siq" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>

    <hr class="divider">
    
    <h3>👥 <?= __('leadership') ?></h3>
    <div style="margin-bottom: 0.5rem;">
            </div>
    <p><strong>Dr. Halat Rashid</strong></p>
    <p>Charmo University is proud to host a diverse, highly qualified academic staff comprising experienced educators holding MSc and PhD degrees across various scientific, medical, engineering, and educational fields.</p>

    <hr class="divider">
    
    <h3>🔗 <?= __('social_links') ?></h3>
    <ul class="social-links">
        <li><a href="https://chu.edu.iq/" target="_blank">🌐 Official Website (chu.edu.iq)</a></li>
        <li><a href="#" target="_blank">📘 Official Facebook Page</a></li>
        <li><a href="#" target="_blank">▶️ Charmo YouTube Channel</a></li>
        <li><a href="#" target="_blank">💼 Charmo on LinkedIn</a></li>
        <li><a href="#" target="_blank">📚 Ministry Books & Center Updates</a></li>
    </ul>
</div>

<?php if (in_array($page, ['login', 'register'])): ?>
<div class="auth-wrap">
    <div class="auth-brand dynamic-gradient-bg">
        <div style="display:flex; gap: 10px; align-items:center; flex-wrap: wrap;">
            <?= languageSelector() ?>
            <button class="lang-btn toggle-theme-btn" aria-label="Toggle Theme" title="Toggle Dark/Light Mode">🌓</button>
            <button class="lang-btn" onclick="toggleDrawer()">ℹ️ <?= __('about_charmo') ?></button>
        </div>
        <div style="margin-top: 2rem;">
            <h1>🎓 <?= __('welcome_message') ?></h1>
            <p style="margin-top:.75rem;"><?= __('subtitle') ?></p>
        </div>
        <div class="auth-brand-footer">
            <p><?= __('charmo_university') ?></p>
            <p><?= __('kurdistan_iraq') ?></p>
            <p style="margin-top:.5rem;">v<?= APP_VERSION ?></p>
        </div>
    </div>
    <div class="auth-form-panel">
        <div class="auth-form-box">
            <?php if ($error): ?>
            <div class="alert alert-danger">⚠️ <?= e($error) ?></div>
            <?php endif; ?>

            <?php if ($page === 'login'): ?>
            <h2 style="margin-bottom:1.5rem;color:var(--primary);"><?= __('login') ?></h2>
            <form method="POST" novalidate>
                <?= csrfField() ?>
                <div class="form-group">
                    <label for="l-email"><?= __('email') ?></label>
                    <input id="l-email" class="form-control" type="email" name="email" required autocomplete="email" autofocus>
                </div>
                <div class="form-group">
                    <label for="l-pass"><?= __('password') ?></label>
                    <input id="l-pass" class="form-control" type="password" name="password" required autocomplete="current-password">
                </div>
                <button type="submit" class="btn btn-primary w-full btn-lg"><?= __('login') ?></button>
            </form>
            <p class="text-center mt-4 text-muted">
                <?= __('No account') ?> <a href="?page=register&lang=<?= e($current_lang) ?>"><?= __('register') ?></a>
            </p>

            <?php else: ?>
            <h2 style="margin-bottom:1.5rem;color:var(--primary);"><?= __('register') ?></h2>
            <form method="POST" novalidate>
                <?= csrfField() ?>
                <div class="lang-tabs">
                    <button type="button" class="lang-tab active" onclick="switchTab(event,this,'flang','en')">English</button>
                    <button type="button" class="lang-tab"        onclick="switchTab(event,this,'flang','ku')">کوردی</button>
                </div>
                <div id="flang-en" class="lang-content active">
                    <div class="form-group">
                        <label><?= __('name') ?> (English)</label>
                        <input class="form-control" type="text" name="name_en" placeholder="Full name in English" autocomplete="given-name">
                    </div>
                </div>
                <div id="flang-ku" class="lang-content">
                    <div class="form-group">
                        <label><?= __('name') ?> (کوردی)</label>
                        <input class="form-control" type="text" name="name_ku" placeholder="ناوی تەواو بە کوردی" autocomplete="given-name">
                    </div>
                </div>
                <div class="form-group">
                    <label><?= __('email') ?> <span class="required-star">*</span></label>
                    <input class="form-control" type="email" name="email" required autocomplete="email">
                </div>
                <div class="form-group">
                    <label><?= __('student_id') ?> <span class="required-star">*</span></label>
                    <input class="form-control" type="text" name="student_id" required>
                </div>
                <div class="form-group">
                    <label><?= __('department') ?> <span class="required-star">*</span></label>
                    <select class="form-control" name="department" required>
                        <option value=""><?= __('select_option') ?></option>
                        <?php
                        $depts_list = $db->query("SELECT * FROM departments ORDER BY id")->fetchAll();
                        foreach ($depts_list as $dept) {
                            echo '<option value="' . e($dept['code']) . '">' . e(getMultilingual($dept['name'])) . '</option>';
                        }
                        ?>
                    </select>
                </div>
                <div class="grid-2">
                    <div class="form-group">
                        <label><?= __('academic_year') ?></label>
                        <input class="form-control" type="text" name="academic_year" value="<?= date('Y') ?>" pattern="\d{4}">
                    </div>
                    <div class="form-group">
                        <label><?= __('semester') ?></label>
                        <select class="form-control" name="semester">
                            <?php for ($s=1;$s<=8;$s++): ?>
                            <option value="<?= $s ?>"><?= __('semester_'.$s) ?></option>
                            <?php endfor; ?>
                        </select>
                    </div>
                </div>
                <div class="form-group">
                    <label><?= __('password') ?> <span class="required-star">*</span></label>
                    <input class="form-control" type="password" name="password" required minlength="6" autocomplete="new-password">
                </div>
                <button type="submit" class="btn btn-primary w-full btn-lg"><?= __('register') ?></button>
            </form>
            <p class="text-center mt-4 text-muted">
                <?= __('Have an account') ?> <a href="?page=login&lang=<?= e($current_lang) ?>"><?= __('login') ?></a>
            </p>
            <?php endif; ?>
        </div>
    </div>
</div>

<?php else: ?>
<div class="container">

<?php if ($error):   ?><div class="alert alert-danger">⚠️ <?= e($error) ?></div><?php endif; ?>
<?php if ($success): ?><div class="alert alert-success">✅ <?= e($success) ?></div><?php endif; ?>

<?php

if ($page === 'dashboard'):
    requireLogin();
    $user = getCurrentUser();

    if (isAdmin()):
        $totalEvals     = (int)$db->query("SELECT COUNT(*) FROM evaluations")->fetchColumn();
        $activeEvals    = (int)$db->query("SELECT COUNT(*) FROM evaluations WHERE status='active'")->fetchColumn();
        $totalResponses = (int)$db->query("SELECT COUNT(*) FROM responses")->fetchColumn();
        $totalStudents  = (int)$db->query("SELECT COUNT(*) FROM users WHERE role='student'")->fetchColumn();
        $recentEvals    = $db->query("SELECT e.*, (SELECT COUNT(*) FROM responses r WHERE r.evaluation_id=e.id) as resp_count FROM evaluations e ORDER BY created_at DESC LIMIT 8")->fetchAll();
?>
    <div class="page-header">
        <div>
            <h1><?= __('dashboard') ?></h1>
            <p class="subtitle"><?= e($user['name']) ?> · <?= __('admin') ?></p>
        </div>
        <a href="?page=create_evaluation" class="btn btn-primary">+ <?= __('create_evaluation') ?></a>
    </div>

    <div class="stats-grid">
        <div class="stat-card">
            <div class="stat-icon">📋</div>
            <div class="stat-value"><?= $totalEvals ?></div>
            <div class="stat-label"><?= __('Total Evaluations') ?></div>
        </div>
        <div class="stat-card green">
            <div class="stat-icon">✅</div>
            <div class="stat-value"><?= $activeEvals ?></div>
            <div class="stat-label"><?= __('Active Evaluations') ?></div>
        </div>
        <div class="stat-card gold">
            <div class="stat-icon">💬</div>
            <div class="stat-value"><?= $totalResponses ?></div>
            <div class="stat-label"><?= __('Total Responses') ?></div>
        </div>
        <div class="stat-card teal">
            <div class="stat-icon">👩‍🎓</div>
            <div class="stat-value"><?= $totalStudents ?></div>
            <div class="stat-label"><?= __('Total Students') ?></div>
        </div>
    </div>

    <div class="card">
        <h3 class="card-title"><?= __('Recent Evaluations') ?></h3>
        <?php if (empty($recentEvals)): ?>
            <div class="empty-state"><div class="empty-icon">📭</div><p><?= __('no_evaluations_found') ?></p></div>
        <?php else: ?>
        <div class="table-wrap">
        <table class="table">
            <thead><tr>
                <th><?= __('Title') ?></th>
                <th><?= __('Status') ?></th>
                <th><?= __('Responses') ?></th>
                <th><?= __('Deadline') ?></th>
                <th><?= __('Actions') ?></th>
            </tr></thead>
            <tbody>
            <?php foreach ($recentEvals as $eval):
                $expired = isEvalExpired($eval);
            ?>
            <tr>
                <td><strong><?= e(getMultilingual($eval['title'])) ?></strong></td>
                <td>
                    <?php if ($expired): ?>
                        <span class="badge badge-warning"><?= __('expired') ?></span>
                    <?php elseif ($eval['status'] === 'active'): ?>
                        <span class="badge badge-success"><?= __('active') ?></span>
                    <?php else: ?>
                        <span class="badge badge-secondary"><?= __('closed') ?></span>
                    <?php endif; ?>
                </td>
                <td><?= (int)$eval['resp_count'] ?></td>
                <td class="text-muted"><?= $eval['deadline'] ? e($eval['deadline']) : '—' ?></td>
                <td class="flex gap-1 flex-wrap">
                    <a href="?page=results&id=<?= (int)$eval['id'] ?>" class="btn btn-sm btn-outline"><?= __('view_results') ?></a>
                    <a href="?page=evaluations&action=toggle&id=<?= (int)$eval['id'] ?>" class="btn btn-sm btn-outline"><?= __('toggle') ?></a>
                </td>
            </tr>
            <?php endforeach; ?>
            </tbody>
        </table>
        </div>
        <?php endif; ?>
    </div>

<?php else:
    $myRespStmt = $db->prepare("SELECT COUNT(*) FROM responses WHERE user_id=?");
    $myRespStmt->execute([$user['id']]);
    $responseCount = (int)$myRespStmt->fetchColumn();

    $pendingStmt = $db->prepare("
        SELECT e.* FROM evaluations e
        WHERE e.status='active'
        AND (e.deadline IS NULL OR e.deadline >= CURDATE())
        AND e.id NOT IN (SELECT evaluation_id FROM responses WHERE user_id=?)
        ORDER BY e.deadline IS NULL, e.deadline ASC
    ");
    $pendingStmt->execute([$user['id']]);
    $pendingList = $pendingStmt->fetchAll();
?>
    <div class="page-header">
        <div>
            <h1><?= __('dashboard') ?></h1>
            <p class="subtitle"><?= e($user['name']) ?> · <?= __('department') ?>: <?= e($user['department']) ?></p>
        </div>
    </div>

    <div class="stats-grid">
        <div class="stat-card green">
            <div class="stat-icon">✅</div>
            <div class="stat-value"><?= $responseCount ?></div>
            <div class="stat-label"><?= __('Completed Evaluations') ?></div>
        </div>
        <div class="stat-card gold">
            <div class="stat-icon">⏳</div>
            <div class="stat-value"><?= count($pendingList) ?></div>
            <div class="stat-label"><?= __('Pending Evaluations') ?></div>
        </div>
    </div>

    <?php if (!empty($pendingList)): ?>
    <div class="card">
        <h3 class="card-title"><?= __('Pending Evaluations') ?></h3>
        <?php foreach ($pendingList as $eval):
            $etitle = getMultilingual($eval['title']);
            $edesc  = getMultilingual($eval['description']);
        ?>
        <div style="border-bottom:1px solid var(--border-color);padding:1rem 0;display:flex;justify-content:space-between;align-items:center;gap:1rem;flex-wrap:wrap;">
            <div>
                <h4 style="margin-bottom:.2rem;"><?= e($etitle) ?></h4>
                <?php if ($edesc): ?><p class="text-muted"><?= e(mb_substr($edesc, 0, 120)) ?>…</p><?php endif; ?>
                <?php if ($eval['deadline']): ?><small class="text-muted">📅 <?= __('deadline') ?>: <?= e($eval['deadline']) ?></small><?php endif; ?>
            </div>
            <a href="?page=view_evaluation&id=<?= (int)$eval['id'] ?>" class="btn btn-primary btn-sm">📝 <?= __('submit') ?></a>
        </div>
        <?php endforeach; ?>
    </div>
    <?php else: ?>
    <div class="card empty-state">
        <div class="empty-icon">🎉</div>
        <p><?= __('no_evaluations') ?></p>
    </div>
    <?php endif; ?>
<?php endif; ?>

<?php
elseif ($page === 'evaluations'):
    requireLogin();
    $evaluations = $db->query("SELECT e.*, (SELECT COUNT(*) FROM responses r WHERE r.evaluation_id=e.id) as resp_count FROM evaluations e ORDER BY created_at DESC")->fetchAll();
?>
<div class="page-header">
    <h1><?= __('evaluations') ?></h1>
    <?php if (isAdmin()): ?>
    <a href="?page=create_evaluation" class="btn btn-primary">+ <?= __('create_evaluation') ?></a>
    <?php endif; ?>
</div>

<?php if (empty($evaluations)): ?>
    <div class="card empty-state"><div class="empty-icon">📭</div><p><?= __('no_evaluations_found') ?></p></div>
<?php else: ?>
<div class="grid-3">
    <?php foreach ($evaluations as $eval):
        $expired = isEvalExpired($eval);
        $alreadyDone = false;
        if (!isAdmin()) {
            $chk = $db->prepare("SELECT id FROM responses WHERE evaluation_id=? AND user_id=?");
            $chk->execute([(int)$eval['id'], (int)$_SESSION['user_id']]);
            $alreadyDone = (bool)$chk->fetch();
        }
        $canSubmit = !isAdmin() && $eval['status']==='active' && !$expired && !$alreadyDone;
    ?>
    <div class="card eval-card" style="border-top: 3px solid <?= $eval['status']==='active' && !$expired ? 'var(--success)' : 'var(--border-color)' ?>;">
        <div class="flex justify-between mb-2 gap-1">
            <?php if ($expired): ?>
                <span class="badge badge-warning"><?= __('expired') ?></span>
            <?php elseif ($eval['status'] === 'active'): ?>
                <span class="badge badge-success"><?= __('active') ?></span>
            <?php else: ?>
                <span class="badge badge-secondary"><?= __('closed') ?></span>
            <?php endif; ?>
            <span class="badge badge-primary"><?= __('semester') ?> <?= (int)$eval['semester'] ?></span>
        </div>
        <h3 style="margin-bottom:.4rem;font-size:1rem;"><?= e(getMultilingual($eval['title'])) ?></h3>
        <p class="text-muted" style="min-height:42px;font-size:.85rem;">
            <?php $desc = getMultilingual($eval['description']); echo $desc ? e(mb_substr($desc,0,100)).'…' : ''; ?>
        </p>
        <div class="flex gap-2 mt-2" style="font-size:.82rem;color:var(--text-muted);">
            <span>📊 <?= (int)$eval['resp_count'] ?> <?= __('responses') ?></span>
            <?php if ($eval['deadline']): ?><span>📅 <?= e($eval['deadline']) ?></span><?php endif; ?>
        </div>
        <div class="card-footer">
            <?php if ($canSubmit): ?>
                <a href="?page=view_evaluation&id=<?= (int)$eval['id'] ?>" class="btn btn-sm btn-primary">📝 <?= __('submit') ?></a>
            <?php elseif (!isAdmin() && $alreadyDone): ?>
                <span class="badge badge-success">✅ <?= __('Completed Evaluations') ?></span>
            <?php endif; ?>
            <a href="?page=results&id=<?= (int)$eval['id'] ?>" class="btn btn-sm btn-outline">📈 <?= __('view_results') ?></a>
            <?php if (isAdmin()): ?>
            <a href="?page=evaluations&action=toggle&id=<?= (int)$eval['id'] ?>" class="btn btn-sm btn-outline"><?= __('toggle') ?></a>
            <a href="?page=evaluations&action=delete&id=<?= (int)$eval['id'] ?>" class="btn btn-sm btn-danger" onclick="return confirm(<?= json_encode(__('confirm_delete')) ?>)">🗑</a>
            <?php endif; ?>
        </div>
    </div>
    <?php endforeach; ?>
</div>
<?php endif; ?>

<?php
elseif ($page === 'view_evaluation' && isset($_GET['id'])):
    requireLogin();
    $eval_id = (int)$_GET['id'];

    $evalStmt = $db->prepare("SELECT * FROM evaluations WHERE id=? AND status='active'");
    $evalStmt->execute([$eval_id]);
    $evaluation = $evalStmt->fetch();

    if (!$evaluation || isEvalExpired($evaluation)) { header('Location: ?page=evaluations'); exit; }

    $chk = $db->prepare("SELECT id FROM responses WHERE evaluation_id=? AND user_id=?");
    $chk->execute([$eval_id, (int)$_SESSION['user_id']]);
    if ($chk->fetch()) { header('Location: ?page=results&id='.$eval_id); exit; }

    $qStmt = $db->prepare("SELECT * FROM questions WHERE evaluation_id=? ORDER BY question_order");
    $qStmt->execute([$eval_id]);
    $questionList = $qStmt->fetchAll();
    $etitle = getMultilingual($evaluation['title']);
    $edesc  = getMultilingual($evaluation['description']);
?>
<div class="page-header">
    <div>
        <h1><?= e($etitle) ?></h1>
        <?php if ($edesc): ?><p class="subtitle"><?= e($edesc) ?></p><?php endif; ?>
    </div>
    <a href="?page=evaluations" class="btn btn-outline">← <?= __('back') ?></a>
</div>

<div class="card">
    <?php if (empty($questionList)): ?>
        <div class="empty-state"><p><?= __('No questions added') ?></p></div>
    <?php else: ?>
    <form method="POST" action="?page=submit_response" novalidate id="eval-form">
        <?= csrfField() ?>
        <input type="hidden" name="evaluation_id" value="<?= $eval_id ?>">

        <?php foreach ($questionList as $qi => $q):
            $qText = getMultilingual($q['text']);
            $options = $q['options'] ? json_decode($q['options'], true) : [];
        ?>
        <div class="form-group" style="padding: 1rem; border-radius: var(--radius); background: <?= $qi % 2 === 0 ? 'var(--table-hover)' : 'var(--bg-card)' ?>; margin-bottom: .8rem; border: 1px solid var(--border-color);">
            <label style="font-size:.95rem;font-weight:600;">
                <?= (int)$qi + 1 ?>. <?= e($qText) ?>
                <?php if ($q['is_required']): ?><span class="required-star">*</span><?php endif; ?>
            </label>

            <?php if ($q['type'] === 'rating'): ?>
            <div class="rating-group">
                <?php for ($i=1;$i<=5;$i++): ?>
                <div class="rating-option">
                    <input type="radio" id="r<?= (int)$q['id'] ?>_<?= $i ?>" name="q_<?= (int)$q['id'] ?>" value="<?= $i ?>" <?= $q['is_required'] ? 'required' : '' ?>>
                    <label for="r<?= (int)$q['id'] ?>_<?= $i ?>">
                        <span class="star">⭐</span>
                        <span><?= $i ?></span>
                    </label>
                </div>
                <?php endfor; ?>
            </div>

            <?php elseif ($q['type'] === 'choice' && !empty($options)): ?>
            <div style="margin-top:.5rem;display:flex;flex-direction:column;gap:.4rem;">
                <?php foreach ($options as $oi => $opt):
                    $optText = $opt[$current_lang] ?? $opt['en'] ?? '';
                ?>
                <label style="display:flex;align-items:center;gap:.5rem;cursor:pointer;padding:.4rem .6rem;border-radius:var(--radius-sm);transition:background var(--transition);" onmouseover="this.style.background='var(--primary-light)'" onmouseout="this.style.background='transparent'">
                    <input type="radio" name="q_<?= (int)$q['id'] ?>" value="<?= e($optText) ?>" <?= $q['is_required'] ? 'required' : '' ?>>
                    <?= e($optText) ?>
                </label>
                <?php endforeach; ?>
            </div>

            <?php else: ?>
            <textarea class="form-control mt-2" name="q_<?= (int)$q['id'] ?>" rows="3" <?= $q['is_required'] ? 'required' : '' ?> placeholder="…"></textarea>
            <?php endif; ?>
        </div>
        <?php endforeach; ?>

        <button type="submit" class="btn btn-primary btn-lg w-full mt-4">🚀 <?= __('submit') ?></button>
    </form>
    <?php endif; ?>
</div>

<?php
elseif ($page === 'results'):
    requireLogin();

    if (isset($_GET['id'])):
        $eval_id = (int)$_GET['id'];
        $evalStmt = $db->prepare("SELECT * FROM evaluations WHERE id=?");
        $evalStmt->execute([$eval_id]);
        $evaluation = $evalStmt->fetch();
        if (!$evaluation) { header('Location: ?page=results'); exit; }

        $qStmt = $db->prepare("SELECT * FROM questions WHERE evaluation_id=? ORDER BY question_order");
        $qStmt->execute([$eval_id]);
        $questionList = $qStmt->fetchAll();

        $totalResp = (int)$db->query("SELECT COUNT(*) FROM responses WHERE evaluation_id=$eval_id")->fetchColumn();
        $overallAvg = calculateAverageRating($db, $eval_id);
?>
    <div class="page-header">
        <div>
            <h1><?= e(getMultilingual($evaluation['title'])) ?></h1>
            <p class="subtitle">
                <?= $totalResp ?> <?= __('responses') ?>
                <?php if ($overallAvg > 0): ?> · ⭐ <?= __('Overall Avg') ?>: <?= $overallAvg ?>/5<?php endif; ?>
            </p>
        </div>
        <div class="flex gap-2">
            <a href="?page=results" class="btn btn-outline">← <?= __('back') ?></a>
            <?php if (isAdmin()): ?>
            <a href="?page=export_results&id=<?= $eval_id ?>" class="btn btn-secondary">⬇️ <?= __('export') ?></a>
            <?php endif; ?>
        </div>
    </div>

    <?php if ($totalResp === 0): ?>
        <div class="card empty-state"><div class="empty-icon">📭</div><p><?= __('No responses yet') ?></p></div>
    <?php else: ?>
        <?php
        $chartIdx = 0;
        foreach ($questionList as $q):
            $qText = getMultilingual($q['text']);

            if ($q['type'] === 'rating'):
                $avg  = calculateAverageRating($db, $eval_id, (int)$q['id']);
                $dist = getResponseDistribution($db, (int)$q['id']);
                $totalQ = array_sum($dist);
                $canvasId = 'chart_' . $chartIdx++;
        ?>
        <div class="card">
            <h3 style="font-size:1rem;margin-bottom:.8rem;"><?= e($qText) ?></h3>
            <div class="flex align-center gap-3 mb-4 flex-wrap">
                <div style="background:var(--primary-light);padding:.8rem 1.4rem;border-radius:var(--radius);text-align:center;">
                    <div style="font-size:2rem;font-weight:700;color:var(--primary);"><?= $avg ?></div>
                    <div class="text-muted text-small">/ 5 ⭐</div>
                </div>
                <div style="flex:1;min-width:200px;">
                    <?php for ($i=5;$i>=1;$i--):
                        $pct = $totalQ > 0 ? round($dist[$i] / $totalQ * 100) : 0;
                    ?>
                    <div style="display:flex;align-items:center;gap:.6rem;margin:.3rem 0;">
                        <span style="width:24px;text-align:right;font-size:.82rem;font-weight:600;"><?= $i ?>⭐</span>
                        <div class="progress" style="flex:1;">
                            <div class="progress-bar" style="width:<?= $pct ?>%;"><?php if($pct>=8):echo $pct.'%';endif;?></div>
                        </div>
                        <span style="width:52px;font-size:.8rem;color:var(--text-muted);"><?= $dist[$i] ?> (<?= $pct ?>%)</span>
                    </div>
                    <?php endfor; ?>
                </div>
            </div>
            <div class="chart-container">
                <canvas id="<?= $canvasId ?>"></canvas>
            </div>
        </div>
        <script>
        (function(){
            var ctx = document.getElementById('<?= $canvasId ?>').getContext('2d');
            new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: ['1⭐','2⭐','3⭐','4⭐','5⭐'],
                    datasets: [{
                        label: '<?= e($qText) ?>',
                        data: [<?= implode(',', array_values($dist)) ?>],
                        backgroundColor: ['#ef4444','#f97316','#eab308','#84cc16','#22c55e'],
                        borderRadius: 6,
                    }]
                },
                options: {
                    responsive: true, maintainAspectRatio: false,
                    plugins: { legend: { display: false } },
                    scales: { y: { beginAtZero: true, ticks: { stepSize: 1 } } }
                }
            });
        })();
        </script>

        <?php elseif ($q['type'] === 'choice'):
            $ansStmt = $db->prepare("SELECT answer, COUNT(*) as cnt FROM answers WHERE question_id=? GROUP BY answer ORDER BY cnt DESC");
            $ansStmt->execute([(int)$q['id']]);
            $choices = $ansStmt->fetchAll();
            $choiceTotal = array_sum(array_column($choices, 'cnt'));
            $canvasId2 = 'chart_' . $chartIdx++;
        ?>
        <div class="card">
            <h3 style="font-size:1rem;margin-bottom:.8rem;"><?= e($qText) ?></h3>
            <div class="table-wrap">
            <table class="table">
                <thead><tr><th><?= __('Answer') ?></th><th><?= __('Count') ?></th><th><?= __('Percentage') ?></th></tr></thead>
                <tbody>
                <?php foreach ($choices as $c):
                    $pct = $choiceTotal > 0 ? round($c['cnt'] / $choiceTotal * 100, 1) : 0;
                ?>
                <tr>
                    <td><?= e((string)$c['answer']) ?></td>
                    <td><?= (int)$c['cnt'] ?></td>
                    <td>
                        <div style="display:flex;align-items:center;gap:.5rem;">
                            <div class="progress" style="width:100px;"><div class="progress-bar" style="width:<?= $pct ?>%;"></div></div>
                            <span class="text-small"><?= $pct ?>%</span>
                        </div>
                    </td>
                </tr>
                <?php endforeach; ?>
                </tbody>
            </table>
            </div>
            <div class="chart-container" style="height:180px;margin-top:.5rem;">
                <canvas id="<?= $canvasId2 ?>"></canvas>
            </div>
        </div>
        <script>
        (function(){
            var ctx = document.getElementById('<?= $canvasId2 ?>').getContext('2d');
            new Chart(ctx, {
                type: 'doughnut',
                data: {
                    labels: <?= json_encode(array_column($choices, 'answer')) ?>,
                    datasets: [{ data: <?= json_encode(array_column($choices, 'cnt')) ?>, borderWidth: 2, hoverOffset: 4 }]
                },
                options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { position: 'right', labels: { color: 'var(--text-main)' } } } }
            });
        })();
        </script>

        <?php else:
            $txtStmt = $db->prepare("
                SELECT a.answer, r.submitted_at, u.department
                FROM answers a
                JOIN responses r ON a.response_id=r.id
                LEFT JOIN users u ON r.user_id=u.id
                WHERE a.question_id=? AND a.answer IS NOT NULL AND a.answer<>''
                ORDER BY r.submitted_at DESC
                LIMIT 50
            ");
            $txtStmt->execute([(int)$q['id']]);
            $textAnswers = $txtStmt->fetchAll();
        ?>
        <div class="card">
            <h3 style="font-size:1rem;margin-bottom:.8rem;"><?= e($qText) ?></h3>
            <?php if (empty($textAnswers)): ?>
                <p class="text-muted"><?= __('no_text_responses') ?></p>
            <?php else: ?>
                <div style="max-height:400px;overflow-y:auto;">
                <?php foreach ($textAnswers as $a): ?>
                <div style="border-bottom:1px solid var(--border-color);padding:.7rem 0;">
                    <p style="font-size:.9rem;"><?= e((string)$a['answer']) ?></p>
                    <small class="text-muted"><?= e((string)($a['department'] ?? '—')) ?> · <?= date('Y-m-d', strtotime($a['submitted_at'])) ?></small>
                </div>
                <?php endforeach; ?>
                </div>
            <?php endif; ?>
        </div>
        <?php endif; endforeach; ?>
    <?php endif; ?>

<?php else:
    $evaluations = $db->query("
        SELECT e.*,
               COUNT(r.id)               as response_count,
               AVG(a.rating_value)       as avg_rating
        FROM evaluations e
        LEFT JOIN responses r ON e.id=r.evaluation_id
        LEFT JOIN answers a   ON r.id=a.response_id AND a.rating_value IS NOT NULL
        GROUP BY e.id
        ORDER BY e.created_at DESC
    ")->fetchAll();
?>
    <div class="page-header"><h1><?= __('results') ?></h1></div>
    <?php if (empty($evaluations)): ?>
        <div class="card empty-state"><div class="empty-icon">📊</div><p><?= __('no_evaluations_found') ?></p></div>
    <?php else: ?>
    <div class="grid-3">
        <?php foreach ($evaluations as $eval): ?>
        <div class="card">
            <div class="flex justify-between mb-2 gap-1">
                <span class="badge <?= $eval['status']==='active' ? 'badge-success' : 'badge-secondary' ?>"><?= __($eval['status']) ?></span>
                <span class="badge badge-info"><?= (int)$eval['response_count'] ?> <?= __('responses') ?></span>
            </div>
            <h3 style="font-size:.95rem;margin-bottom:.4rem;"><?= e(getMultilingual($eval['title'])) ?></h3>
            <p class="text-muted text-small"><?= e((string)$eval['academic_year']) ?> · <?= __('semester') ?> <?= (int)$eval['semester'] ?></p>
            <?php if ($eval['avg_rating'] > 0): ?>
            <p style="margin-top:.5rem;font-weight:600;color:var(--secondary);">⭐ <?= round((float)$eval['avg_rating'], 2) ?> / 5</p>
            <?php endif; ?>
            <div style="margin-top:1rem;">
                <a href="?page=results&id=<?= (int)$eval['id'] ?>" class="btn btn-primary w-full">📊 <?= __('view_results') ?></a>
            </div>
        </div>
        <?php endforeach; ?>
    </div>
    <?php endif; ?>
<?php endif;

elseif ($page === 'create_evaluation'):
    requireAdmin();
?>
<div class="page-header">
    <h1><?= __('create_evaluation') ?></h1>
    <a href="?page=evaluations" class="btn btn-outline">← <?= __('back') ?></a>
</div>

<form method="POST" id="eval-form" onsubmit="return prepareSubmit()">
    <?= csrfField() ?>
    <input type="hidden" name="questions_json" id="questions-json" value="[]">
    <div class="grid-2">

        <div class="card">
            <h3 class="card-title"><?= __('Evaluation Details') ?></h3>
            <div class="lang-tabs">
                <button type="button" class="lang-tab active" onclick="switchTab(event,this,'elang','en')">English</button>
                <button type="button" class="lang-tab"        onclick="switchTab(event,this,'elang','ku')">کوردی</button>
            </div>
            <div id="elang-en" class="lang-content active">
                <div class="form-group">
                    <label><?= __('Title') ?> (English) <span class="required-star">*</span></label>
                    <input class="form-control" type="text" name="title_en" required>
                </div>
                <div class="form-group">
                    <label><?= __('description') ?> (English)</label>
                    <textarea class="form-control" name="description_en" rows="3"></textarea>
                </div>
            </div>
            <div id="elang-ku" class="lang-content">
                <div class="form-group">
                    <label><?= __('Title') ?> (کوردی) <span class="required-star">*</span></label>
                    <input class="form-control" type="text" name="title_ku">
                </div>
                <div class="form-group">
                    <label><?= __('description') ?> (کوردی)</label>
                    <textarea class="form-control" name="description_ku" rows="3"></textarea>
                </div>
            </div>
            <div class="grid-2">
                <div class="form-group">
                    <label><?= __('academic_year') ?></label>
                    <input class="form-control" type="text" name="academic_year" value="<?= date('Y') ?>" pattern="\d{4}">
                </div>
                <div class="form-group">
                    <label><?= __('semester') ?></label>
                    <select class="form-control" name="semester">
                        <?php for ($s=1;$s<=8;$s++): ?>
                        <option value="<?= $s ?>"><?= __('semester_'.$s) ?></option>
                        <?php endfor; ?>
                    </select>
                </div>
            </div>
            <div class="form-group">
                <label><?= __('deadline') ?></label>
                <input class="form-control" type="date" name="deadline" min="<?= date('Y-m-d') ?>">
            </div>
        </div>

        <div class="card">
            <div class="flex justify-between align-center mb-4 flex-wrap gap-2">
                <h3><?= __('questions') ?></h3>
                <div class="flex gap-1 flex-wrap">
                    <button type="button" class="btn btn-sm btn-outline" onclick="addQuestion('rating')">⭐ <?= __('rating') ?></button>
                    <button type="button" class="btn btn-sm btn-outline" onclick="addQuestion('choice')">🔘 <?= __('multiple_choice') ?></button>
                    <button type="button" class="btn btn-sm btn-outline" onclick="addQuestion('text')">📝 <?= __('text_answer') ?></button>
                </div>
            </div>
            <div id="questions-list">
                <div class="empty-state" style="padding:2rem 0;">
                    <div class="empty-icon">❓</div>
                    <p><?= __('No questions added') ?></p>
                </div>
            </div>
            <button type="submit" class="btn btn-primary btn-lg w-full mt-4">✅ <?= __('create_evaluation') ?></button>
        </div>
    </div>
</form>

<?php endif; ?>

</div>
<?php endif; ?>

<footer class="footer">
    <p>© <?= date('Y') ?> <span><?= __('charmo_university') ?></span> · <?= __('kurdistan_iraq') ?> · v<?= APP_VERSION ?></p>
</footer>

<script>
// --- Theme Handling ---
document.addEventListener('DOMContentLoaded', () => {
    const toggleBtns = document.querySelectorAll('.toggle-theme-btn');
    toggleBtns.forEach(btn => {
        btn.addEventListener('click', () => {
            const currentTheme = document.documentElement.getAttribute('data-theme');
            const newTheme = currentTheme === 'dark' ? 'light' : 'dark';
            document.documentElement.setAttribute('data-theme', newTheme);
            localStorage.setItem('theme', newTheme);
        });
    });
});

// --- Drawer Handling ---
function toggleDrawer() {
    document.getElementById('infoDrawer').classList.toggle('open');
    document.getElementById('drawerOverlay').classList.toggle('open');
}

// --- UI Scripts ---
function switchTab(e, btn, prefix, lang) {
    const group = btn.closest('.card, .auth-form-box, .question-item');
    if (!group) return;
    group.querySelectorAll('.lang-tab').forEach(t => t.classList.remove('active'));
    group.querySelectorAll('.lang-content').forEach(c => c.classList.remove('active'));
    btn.classList.add('active');
    const el = document.getElementById(prefix + '-' + lang);
    if (el) el.classList.add('active');
}

(function() {
    if (!document.getElementById('eval-form')) return;

    let questions = [];
    let qCounter  = 0;

    const STR = {
        rating:     '⭐ <?= __('rating') ?>',
        choice:     '🔘 <?= __('multiple_choice') ?>',
        text:       '📝 <?= __('text_answer') ?>',
        required:   '<?= __('required') ?>',
        addOption:  '+ <?= __('add_option') ?>',
        noQ:        <?= json_encode(__('No questions added')) ?>,
        emptyIcon:  '❓',
    };

    window.addQuestion = function(type) {
        const id = 'q' + (++qCounter);
        questions.push({
            id, type,
            text_en: '', text_ku: '',
            required: true,
            options: type === 'choice' ? [
                {en:'Option 1', ku:'بژاردەی ١'},
                {en:'Option 2', ku:'بژاردەی ٢'}
            ] : [],
            category: 'general'
        });
        render();
    };

    window.removeQuestion = function(id) {
        questions = questions.filter(q => q.id !== id);
        render();
    };

    window.addOption = function(id) {
        const q = questions.find(q => q.id === id);
        if (q) { q.options.push({en:'',ku:''}); render(); }
    };

    window.removeOption = function(id, idx) {
        const q = questions.find(q => q.id === id);
        if (q) { q.options.splice(idx, 1); render(); }
    };

    window.updateField = function(id, field, value) {
        const q = questions.find(q => q.id === id);
        if (q) q[field] = value;
        sync();
    };

    window.updateOpt = function(id, idx, lang, value) {
        const q = questions.find(q => q.id === id);
        if (q && q.options[idx]) { q.options[idx][lang] = value; sync(); }
    };

    function esc(s) {
        return (s||'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
    }

    function sync() {
        document.getElementById('questions-json').value = JSON.stringify(questions);
    }

    function render() {
        const list = document.getElementById('questions-list');
        if (!questions.length) {
            list.innerHTML = '<div class="empty-state" style="padding:2rem 0;"><div class="empty-icon">' + STR.emptyIcon + '</div><p>' + STR.noQ + '</p></div>';
            sync(); return;
        }
        list.innerHTML = questions.map((q, idx) => {
            const opts = q.type === 'choice' ? `
                <div class="options-container">
                    ${q.options.map((o, oi) => `
                        <div class="option-row">
                            <input class="form-control" type="text" value="${esc(o.en)}" onchange="updateOpt('${q.id}',${oi},'en',this.value)" placeholder="EN">
                            <input class="form-control" type="text" value="${esc(o.ku)}" onchange="updateOpt('${q.id}',${oi},'ku',this.value)" placeholder="KU">
                            <button type="button" class="btn btn-sm btn-outline" onclick="removeOption('${q.id}',${oi})" title="Remove">✖</button>
                        </div>`).join('')}
                    <button type="button" class="btn btn-sm btn-outline" style="margin-top:.4rem;" onclick="addOption('${q.id}')">${STR.addOption}</button>
                </div>` : '';

            return `<div class="question-item" id="qi-${q.id}">
                <div class="question-header">
                    <strong>${idx+1}. ${STR[q.type]}</strong>
                    <button type="button" class="btn btn-sm btn-outline" onclick="removeQuestion('${q.id}')">🗑️</button>
                </div>
                <div class="lang-tabs">
                    <button type="button" class="lang-tab active" onclick="qLang(event,'${q.id}','en')">EN</button>
                    <button type="button" class="lang-tab" onclick="qLang(event,'${q.id}','ku')">KU</button>
                </div>
                <div id="ql-${q.id}-en" class="lang-content active">
                    <input class="form-control" type="text" value="${esc(q.text_en)}" onchange="updateField('${q.id}','text_en',this.value)" placeholder="Question text in English">
                </div>
                <div id="ql-${q.id}-ku" class="lang-content">
                    <input class="form-control" type="text" value="${esc(q.text_ku)}" onchange="updateField('${q.id}','text_ku',this.value)" placeholder="پرسیار بە کوردی">
                </div>
                ${opts}
                <div style="margin-top:.6rem;">
                    <label style="display:flex;align-items:center;gap:.4rem;cursor:pointer;font-size:.85rem;">
                        <input type="checkbox" ${q.required?'checked':''} onchange="updateField('${q.id}','required',this.checked)">
                        ${STR.required}
                    </label>
                </div>
            </div>`;
        }).join('');
        sync();
    }

    window.qLang = function(e, qid, lang) {
        const item = document.getElementById('qi-' + qid);
        if (!item) return;
        item.querySelectorAll('.lang-tab').forEach(t => t.classList.remove('active'));
        item.querySelectorAll('.lang-content').forEach(c => c.classList.remove('active'));
        e.target.classList.add('active');
        const el = document.getElementById('ql-' + qid + '-' + lang);
        if (el) el.classList.add('active');
    };

    window.prepareSubmit = function() { sync(); return true; };
})();

document.querySelectorAll('.alert').forEach(function(alert) {
    setTimeout(function() {
        alert.style.transition = 'opacity .5s';
        alert.style.opacity = '0';
        setTimeout(function() { alert.remove(); }, 500);
    }, 5000);
});
</script>
</body>
</html>
