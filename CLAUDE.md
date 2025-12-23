# CLAUDE.md - AI Assistant Guide for Nota Application

## Project Overview

**Application Name:** Aplikasi Sistem Nota Penjualan (Sales Receipt Application)
**Version:** 1.1 FINAL
**Type:** Point of Sale (POS) / Invoice Management System
**Business Context:** Print shop and internet café (Beliang Net, Palangkaraya, Indonesia)
**Language:** Primarily Indonesian (UI, comments, database)
**Framework:** CodeIgniter 2.x with HMVC (Modular Extensions)
**License:** Free to use and distribute (see README.md)

### Purpose
This web-based application manages sales transactions, inventory, and service orders for a small print shop. It handles product sales (paper, printing, stationery) and IT services (computer repair, installations, etc.).

### Key Features
- Product inventory management with stock tracking
- Service type management
- Sales transactions with shopping cart
- Service order transactions
- Payment status tracking (LUNAS/paid or BON/credit)
- Receipt printing with barcode generation
- Dashboard with statistics

---

## Architecture & Structure

### HMVC Modular Pattern

The application uses **Hierarchical Model-View-Controller (HMVC)** via the MX extension, organizing code into self-contained modules under `/application/nota/`:

```
/application/nota/
├── home/              # Dashboard module
├── stok/              # Inventory management module
├── transaksi/         # Transaction processing module
└── 404/               # Error handling module
```

Each module contains:
- `controllers/` - Request handling
- `models/` - Database operations
- `views/` - HTML templates

### Directory Structure

```
/home/user/nota/
├── application/
│   ├── config/           # App configuration
│   ├── controllers/      # Base controllers (Welcome, Notfound)
│   ├── core/            # Custom MY_Loader, MY_Router for HMVC
│   ├── libraries/       # Zend Framework libraries
│   ├── models/          # Empty (models in modules)
│   ├── nota/            # HMVC modules (main application)
│   ├── third_party/     # MX HMVC library
│   └── views/           # Base views
├── assets/              # Frontend resources (AdminLTE, plugins)
├── db/                  # Database schema (db_nota.sql)
├── system/              # CodeIgniter framework core
└── index.php            # Application entry point
```

---

## Technology Stack

### Backend
- **PHP** (5.x compatible)
- **CodeIgniter 2.x** - MVC framework
- **MX (Modular Extensions)** - HMVC support
- **MySQL/MariaDB** - Database
- **Zend Framework** - Validation & barcode generation (partial)

### Frontend
- **AdminLTE** - Bootstrap-based admin template
- **Bootstrap 3.x** - CSS framework
- **jQuery** - JavaScript library
- **DataTables** - Interactive data tables with server-side processing
- **Select2** - Enhanced select boxes
- **jQuery Gritter** - Notifications
- **PNotify** - Alert notifications
- **jQuery MaskMoney** - Currency input formatting
- **FullCalendar** - Calendar widget
- **Zend_Barcode** - Barcode generation (Code39)

### Development Tools
- Git version control
- Apache with mod_rewrite

---

## Database Schema

**Database Name:** `db_nota`
**Location:** `/db/db_nota.sql`
**Charset:** UTF-8 (utf8_general_ci)

### Tables Overview

#### `tbl_brg` (Products/Items)
```sql
PRIMARY KEY: kd_brg (VARCHAR, e.g., "BL0001")
- nm_brg: Product name
- harga: Price (INT)
- stok_brg: Stock quantity (INT)
- kd_satuan: Unit code (FK to tbl_satuan)
- ket_brg: Description (TEXT)
```

#### `tbl_satuan` (Units of Measurement)
```sql
PRIMARY KEY: kd_satuan (VARCHAR, e.g., "LBR", "PCS")
- ket_satuan: Unit description (e.g., "Lembar", "Pieces")
```

#### `tbl_service` (Service Types)
```sql
PRIMARY KEY: kd_service (VARCHAR, e.g., "SC001")
- nm_service: Service name
- harga_service: Service price (INT)
```

#### `tbl_penjualan_header` (Sales Transaction Header)
```sql
PRIMARY KEY: kd_transaksi (VARCHAR, e.g., "TP0001")
- tgl_transaksi: Transaction timestamp
- kd_pelanggan: Customer code (currently always '-')
- total: Total amount (INT)
- bayar: Amount paid (INT)
- status: Payment status (0=BON/unpaid, 1=LUNAS/paid)
- ket_transaksi: Transaction notes
```

#### `tbl_penjualan_detail` (Sales Transaction Details)
```sql
PRIMARY KEY: id_kd_transaksi (INT, AUTO_INCREMENT)
FOREIGN KEY: kd_transaksi
- kd_brg: Product code
- nm_brg: Product name
- harga: Unit price
- jumlah: Quantity
- status: Item status
```

#### `tbl_service_header` & `tbl_service_detail`
Similar structure to penjualan tables but for service transactions.

#### `tbl_setting` (Application Settings)
```sql
PRIMARY KEY: id (always 1, single row)
- judul_app: Application title
- alamat_app: Business address
- telp: Telephone
- hp: Mobile phone
- email: Email
```

### Auto-Generated Codes
- **Products:** BL0001, BL0002, BL0003...
- **Services:** SC001, SC002, SC003...
- **Transactions:** TP0001, TP0002, TP0003...

---

## Development Conventions

### Coding Standards

#### PHP Conventions
- **Class naming:** PascalCase (e.g., `Nota_penjualan`, `Mod_brg`)
- **Method naming:** snake_case (e.g., `tampil_data()`, `simpan_transaksi()`)
- **Variable naming:** snake_case (e.g., `$kode_trans`, `$nm_brg`)
- **File naming:**
  - Controllers: PascalCase (e.g., `Barang.php`)
  - Models: Prefix with `M_` or `Mod_` (e.g., `M_penjualan.php`, `Mod_brg.php`)
  - Views: Prefix with `v_` (e.g., `v_home.php`, `v_stok_barang.php`)

#### CodeIgniter Patterns
- Controllers extend `MX_Controller`
- Models extend `CI_Model`
- Use `$this->load->model()` in controllers
- Use `$this->load->view()` for rendering
- Database queries use `$this->db` Active Record or raw SQL

#### AJAX Conventions
- Use `echo json_encode()` for JSON responses
- Most CRUD operations use AJAX (no page reloads)
- DataTables uses server-side processing with specific format

### File Organization

#### Controllers (`/application/nota/{module}/controllers/`)
```php
class Barang extends MX_Controller {
    public function __construct() {
        parent::__construct();
        $this->load->model('mod_brg');
    }

    public function index() {
        // Load main view
    }

    public function tambah_barang() {
        // AJAX handler for adding items
    }
}
```

#### Models (`/application/nota/{module}/models/`)
```php
class Mod_brg extends CI_Model {
    public function tampil_data() {
        // Returns query result
        return $this->db->query("SELECT ...")->result();
    }
}
```

#### Views (`/application/nota/{module}/views/`)
- Include header/footer from home module: `$this->load->view('home/v_header')`
- Views contain inline JavaScript for AJAX operations
- Use Bootstrap classes for styling

### URL Routing

```
Base URL: http://localhost/nota/
Default route: /home/home (Dashboard)

Module-based URLs:
- /stok/barang             → Inventory management
- /transaksi/nota_penjualan → Sales transactions
- /transaksi/cetak_nota    → Print receipts
```

### Configuration

#### Database (`/application/config/database.php`)
```php
'hostname' => 'localhost',
'username' => 'root',
'password' => '',
'database' => 'db_nota'
```

#### Autoload (`/application/config/autoload.php`)
```php
Libraries: cart, database, pagination, form_validation
Helpers: url, html, date, form, file, download, text
```

---

## Key Workflows

### 1. Product Management Workflow

**Location:** `/application/nota/stok/controllers/Barang.php`

```
1. View product list → index() loads v_stok_barang.php
2. Add new product → AJAX POST to tambah_barang()
   - Auto-generates product code (BL####)
   - Validates input
   - Inserts into tbl_brg
3. Edit product → AJAX POST to edit_barang()
4. Delete product → AJAX POST to hapus_barang()
```

**DataTables Integration:**
```javascript
$('#datatabel').DataTable({
    processing: true,
    serverSide: true,
    ajax: {
        url: "<?php echo site_url('stok/barang/datatabel')?>",
        type: "POST"
    }
});
```

### 2. Sales Transaction Workflow

**Location:** `/application/nota/transaksi/controllers/Nota_penjualan.php`

```
1. Start transaction → index() loads v_nota_penjualan.php
2. Select products → populate_pilih_barang() fills dropdown
3. Add to cart → pilih_barang() validates stock, adds to cart
4. Review cart → displayed in DataTable
5. Process payment → simpan_transaksi()
   - Choose LUNAS (paid) or BON (credit)
   - Generate transaction code (TP####)
   - Reduce stock
   - Save header and details
   - Clear cart
6. Print receipt → Redirect to cetak_nota with barcode
```

**Stock Validation:**
```php
// Check stock before adding to cart
$cari_brg = $this->m_penjualan->cari_brg($kd_brg)->result();
if ($cari_brg[0]->stok_brg < 1) {
    echo "stok habis";
} else {
    // Add to cart
}
```

### 3. Receipt Printing Workflow

**Location:** `/application/nota/transaksi/controllers/Cetak_Nota.php`

```
1. List transactions → index() shows all receipts
2. View receipt → detail($kd_transaksi)
   - Generates barcode using Zend_Barcode
   - Displays transaction details
   - Print-optimized layout (A5 paper)
3. Print → Browser print function
```

**Barcode Generation:**
```php
Zend_Barcode::factory('code39', 'image',
    array('text' => $kd_trans),
    array()
)->render();
```

---

## Common Tasks Guide

### Adding a New Product
```php
// Controller: stok/barang
// Method: tambah_barang()
// Required fields: nm_brg, harga, stok_brg, kd_satuan, ket_brg
// Auto-generated: kd_brg (BL####)
```

### Creating a Sales Transaction
```php
// Controller: transaksi/nota_penjualan
// Steps:
1. pilih_barang($kd_brg) - Add items to cart
2. hapus_cart($rowid) - Remove items from cart
3. simpan_transaksi() - Process payment
   - POST: pilih_status (LUNAS/BON), bayar_transaksi, ket_trans
```

### Modifying Application Settings
```php
// Database: UPDATE tbl_setting WHERE id = 1
// Fields: judul_app, alamat_app, telp, hp, email
// Currently displayed in dashboard but no edit UI
```

### Adding a New Service Type
```php
// Controller: stok/c_service
// Method: simpan_service()
// Required fields: nm_service, harga_service
// Auto-generated: kd_service (SC###)
```

---

## Security Considerations

### CRITICAL SECURITY ISSUES

⚠️ **WARNING:** This application has significant security vulnerabilities and should NOT be deployed in production or on public-facing servers without major security enhancements.

#### 1. No Authentication System
- **Issue:** No login, user management, or access control
- **Impact:** Anyone can access all functions
- **Fix Required:** Implement user authentication with sessions and role-based access control

#### 2. SQL Injection Vulnerabilities
- **Issue:** Direct SQL string concatenation without prepared statements
- **Example:**
  ```php
  // VULNERABLE CODE
  $query = "INSERT INTO tbl_penjualan_header VALUES('".$kode_trans."', ...)";
  ```
- **Impact:** Attackers can manipulate database
- **Fix Required:** Use CodeIgniter Query Binding or Active Record

**SECURE APPROACH:**
```php
// Use query bindings
$sql = "INSERT INTO tbl_penjualan_header (kd_transaksi, total) VALUES (?, ?)";
$this->db->query($sql, array($kode_trans, $total));

// OR use Active Record
$data = array('kd_transaksi' => $kode_trans, 'total' => $total);
$this->db->insert('tbl_penjualan_header', $data);
```

#### 3. XSS (Cross-Site Scripting) Vulnerabilities
- **Issue:** User input displayed without sanitization
- **Fix Required:** Use `htmlspecialchars()` or CodeIgniter's `xss_clean()`

#### 4. Database Credentials Exposed
- **Issue:** Root user with no password
- **Fix Required:** Create dedicated database user with limited permissions

#### 5. Development Mode Enabled
- **Issue:** Error reporting shows stack traces
- **Fix Required:** Disable in production (`ENVIRONMENT = 'production'`)

#### 6. No CSRF Protection
- **Issue:** Forms lack CSRF tokens
- **Fix Required:** Enable CodeIgniter CSRF protection in config

### Security Best Practices to Implement

1. **Add Authentication:**
   ```php
   // Create user table
   // Implement login controller
   // Add session checks to all controllers
   if (!$this->session->userdata('logged_in')) {
       redirect('login');
   }
   ```

2. **Use Prepared Statements:**
   ```php
   // Always use query bindings
   $this->db->where('kd_brg', $kd_brg);
   $query = $this->db->get('tbl_brg');
   ```

3. **Sanitize Input:**
   ```php
   $nm_brg = $this->input->post('nm_brg', TRUE); // XSS clean
   ```

4. **Enable CSRF Protection:**
   ```php
   // config/config.php
   $config['csrf_protection'] = TRUE;
   ```

---

## Working with This Codebase

### Prerequisites
- PHP 5.4+ (tested on 5.x/7.x)
- Apache with mod_rewrite enabled
- MySQL/MariaDB 5.x+
- Web browser (Chrome, Firefox recommended)

### Initial Setup

1. **Database Setup:**
   ```bash
   mysql -u root -p
   CREATE DATABASE db_nota;
   USE db_nota;
   SOURCE /home/user/nota/db/db_nota.sql;
   ```

2. **Configure Application:**
   ```php
   // /application/config/database.php
   'hostname' => 'localhost',
   'username' => 'root',
   'password' => 'your_password',
   'database' => 'db_nota'
   ```

3. **Set Base URL (if needed):**
   ```php
   // /application/config/config.php
   $config['base_url'] = 'http://localhost/nota/';
   ```

4. **Ensure .htaccess is working:**
   ```apache
   # Test clean URLs
   # Should work: /stok/barang
   # Not: /index.php/stok/barang
   ```

### Development Workflow

#### Making Changes

1. **Adding a New Module:**
   ```
   /application/nota/new_module/
   ├── controllers/
   │   └── New_controller.php
   ├── models/
   │   └── M_new.php
   └── views/
       └── v_new.php
   ```

2. **Adding Menu Items:**
   Edit `/application/nota/home/views/v_menu.php`

3. **Modifying Database:**
   - Update schema in `/db/db_nota.sql`
   - Keep migrations in comments for documentation

#### Testing Changes

1. **Test in Browser:**
   - Clear browser cache
   - Test AJAX operations in browser console
   - Check for JavaScript errors (F12 Developer Tools)

2. **Database Verification:**
   ```sql
   -- Check data after operations
   SELECT * FROM tbl_penjualan_header ORDER BY tgl_transaksi DESC LIMIT 10;
   ```

3. **Error Debugging:**
   ```php
   // Enable CodeIgniter profiler
   $this->output->enable_profiler(TRUE);
   ```

### Common Issues & Solutions

#### 1. "404 Page Not Found" on all pages
- **Cause:** mod_rewrite not enabled or .htaccess not working
- **Fix:**
  ```bash
  sudo a2enmod rewrite
  sudo service apache2 restart
  ```

#### 2. "No database selected" error
- **Cause:** Database not created or config incorrect
- **Fix:** Verify database.php settings and import SQL

#### 3. DataTables not loading
- **Cause:** JavaScript errors or AJAX endpoint issues
- **Fix:** Check browser console and verify controller methods exist

#### 4. Shopping cart persists between sessions
- **Cause:** Session not cleared
- **Fix:** Call `$this->cart->destroy()` on logout

#### 5. Stock not updating after sale
- **Cause:** Logic error in transaction processing
- **Fix:** Check `simpan_transaksi()` stock reduction code

---

## Code Modification Guidelines

### When Adding Features

1. **Follow HMVC Structure:**
   - Create new module in `/application/nota/`
   - Keep related MVC files together
   - Use existing modules as templates

2. **Maintain Consistency:**
   - Follow existing naming conventions
   - Use same coding style
   - Keep Indonesian naming for business terms

3. **Update This File:**
   - Document new modules
   - Add to workflows section
   - Update security notes if applicable

### When Fixing Bugs

1. **Identify Root Cause:**
   - Check controller logic
   - Verify database queries
   - Test with browser console

2. **Test Thoroughly:**
   - Test happy path
   - Test edge cases (empty stock, zero values)
   - Test AJAX responses

3. **Document Changes:**
   - Add comments explaining fix
   - Update CLAUDE.md if architecture changes

### Code Quality Standards

#### DO:
- ✅ Use CodeIgniter's Active Record for queries
- ✅ Validate all user input
- ✅ Handle errors gracefully
- ✅ Add comments for complex logic
- ✅ Keep methods focused and small
- ✅ Use meaningful variable names
- ✅ Follow DRY (Don't Repeat Yourself)

#### DON'T:
- ❌ Use raw SQL with user input
- ❌ Echo directly in controllers (use views)
- ❌ Hardcode configuration values
- ❌ Leave debug statements (`var_dump`, `print_r`)
- ❌ Mix business logic in views
- ❌ Create global variables
- ❌ Ignore error handling

---

## Module Reference

### Home Module (`/application/nota/home/`)

**Purpose:** Dashboard and main layout

**Controllers:**
- `Home.php`: Dashboard display with statistics

**Models:**
- `Mod_home.php`: Settings retrieval

**Views:**
- `v_home.php`: Main dashboard layout
- `v_header.php`: HTML head, navigation, sidebar (included by all pages)
- `v_footer.php`: JavaScript includes, closing tags
- `v_menu.php`: Left sidebar menu structure

**Key Methods:**
```php
Home::index()          // Dashboard page
Home::konfigurasi()    // Settings display (no edit function yet)
```

### Stok Module (`/application/nota/stok/`)

**Purpose:** Inventory and service management

**Controllers:**
- `Barang.php`: Product CRUD operations
- `C_service.php`: Service type CRUD operations

**Models:**
- `Mod_brg.php`: Product database operations
- `Mod_satuan.php`: Unit operations
- `Mod_service.php`: Service operations

**Views:**
- `v_stok_barang.php`: Product management interface
- `v_stok_satuan.php`: Units management interface
- `v_stok_service.php`: Service types interface

**Key Methods:**
```php
Barang::index()            // Product list view
Barang::datatabel()        // DataTables AJAX endpoint
Barang::tambah_barang()    // Add new product
Barang::edit_barang()      // Update product
Barang::hapus_barang()     // Delete product
Barang::auto_code()        // Generate next product code

C_service::index()         // Service list view
C_service::simpan_service() // Add service
C_service::edit_service()  // Update service
```

### Transaksi Module (`/application/nota/transaksi/`)

**Purpose:** Sales and service transaction processing

**Controllers:**
- `Nota_penjualan.php`: Sales transactions with cart
- `Nota_service.php`: Service transactions
- `Cetak_Nota.php`: Receipt printing and history

**Models:**
- `M_penjualan.php`: Sales transaction operations
- `M_service.php`: Service transaction operations
- `M_nota.php`: Receipt/print operations

**Views:**
- `v_nota_penjualan.php`: Sales transaction form with cart
- `v_nota_service.php`: Service order form
- `v_cetak_nota.php`: Receipt list
- `v_detail_cetak.php`: Print-ready receipt layout with barcode

**Key Methods:**
```php
Nota_penjualan::index()              // Transaction form
Nota_penjualan::populate_pilih_barang() // Product dropdown
Nota_penjualan::pilih_barang()       // Add to cart with stock check
Nota_penjualan::hapus_cart()         // Remove from cart
Nota_penjualan::simpan_transaksi()   // Process payment & save

Cetak_Nota::index()                  // Receipt list
Cetak_Nota::detail($kd_transaksi)    // Print receipt with barcode
```

---

## Testing & Quality Assurance

### Manual Testing Checklist

#### Product Management
- [ ] Add new product with all fields
- [ ] Edit existing product
- [ ] Delete product (check if used in transactions)
- [ ] Verify auto-code generation increments correctly
- [ ] Test with special characters in product name
- [ ] Test with very large/small prices
- [ ] Test with negative stock (should not allow)

#### Sales Transactions
- [ ] Add multiple items to cart
- [ ] Remove items from cart
- [ ] Try adding out-of-stock items (should block)
- [ ] Try adding more quantity than available (should block)
- [ ] Process LUNAS payment with exact amount
- [ ] Process LUNAS payment with overpayment (verify change calculation)
- [ ] Process BON payment
- [ ] Verify stock decreases after transaction
- [ ] Check transaction appears in cetak_nota list
- [ ] Print receipt and verify barcode

#### Service Transactions
- [ ] Add new service type
- [ ] Create service order
- [ ] Verify service transaction saves correctly
- [ ] Print service receipt

#### UI/UX Testing
- [ ] Test on Chrome, Firefox, Safari
- [ ] Test responsive layout on mobile (AdminLTE)
- [ ] Verify notifications appear correctly
- [ ] Check all menu links work
- [ ] Verify DataTables pagination, search, sort

#### Edge Cases
- [ ] Empty cart checkout attempt
- [ ] Concurrent transactions
- [ ] Very long product/service names
- [ ] Special characters in input fields
- [ ] Browser back button during transaction

### Debugging Tools

```php
// Enable CodeIgniter profiler
$this->output->enable_profiler(TRUE);

// Log database queries
log_message('debug', $this->db->last_query());

// Print variable for debugging (remove before commit)
echo '<pre>' . print_r($variable, true) . '</pre>';

// JavaScript console debugging
console.log('Variable:', variable);
```

---

## Deployment Guidelines

### Pre-Deployment Checklist

- [ ] Change `ENVIRONMENT` to `production` in index.php
- [ ] Set secure database credentials
- [ ] Remove all debug statements and profilers
- [ ] Test all critical paths
- [ ] Backup existing database
- [ ] Enable CSRF protection
- [ ] Implement authentication system
- [ ] Fix SQL injection vulnerabilities
- [ ] Test on production-like environment
- [ ] Document any environment-specific config

### Production Configuration

```php
// index.php
define('ENVIRONMENT', 'production');

// config/database.php
'hostname' => 'localhost',
'username' => 'nota_user',  // NOT root
'password' => 'strong_password_here',
'database' => 'db_nota',
'db_debug' => FALSE  // Disable error display

// config/config.php
$config['log_threshold'] = 1;  // Only errors
$config['csrf_protection'] = TRUE;
$config['encryption_key'] = 'generate_random_32_char_key_here';
```

### Server Requirements

```
PHP >= 5.4 (recommended 7.4+)
MySQL >= 5.5
Apache with mod_rewrite
PHP Extensions:
  - mysqli
  - gd (for barcode generation)
  - session
  - json
```

### Performance Optimization

```php
// Enable caching in config/config.php
$config['cache_path'] = APPPATH . 'cache/';

// Cache database queries
$this->db->cache_on();

// Optimize database indexes
CREATE INDEX idx_kd_transaksi ON tbl_penjualan_detail(kd_transaksi);
CREATE INDEX idx_tgl_transaksi ON tbl_penjualan_header(tgl_transaksi);
```

---

## Git Workflow

### Branch Strategy

```
main/master           → Production-ready code
claude/*              → AI assistant feature branches
feature/*             → New feature development
bugfix/*              → Bug fixes
```

### Commit Message Format

```
feat: Add customer management module
fix: Resolve stock calculation error in transactions
refactor: Improve SQL query security in models
docs: Update CLAUDE.md with new module info
style: Format code in Barang controller
```

### Common Git Operations

```bash
# Check current branch
git status

# Create and switch to new branch
git checkout -b claude/feature-name-sessionid

# Stage changes
git add .

# Commit with message
git commit -m "feat: Add feature description"

# Push to remote
git push -u origin claude/feature-name-sessionid

# Pull latest changes
git pull origin main
```

---

## Troubleshooting Guide

### Database Connection Errors

```
Error: "A Database Error Occurred"
Solution:
1. Check database.php credentials
2. Verify MySQL service is running: sudo service mysql status
3. Check database exists: SHOW DATABASES;
4. Test connection: mysql -u root -p db_nota
```

### Session Issues

```
Error: Cart not persisting / Session lost
Solution:
1. Check session files writable: chmod 777 application/cache/
2. Verify session config in config.php
3. Check browser accepts cookies
4. Clear browser cache and cookies
```

### AJAX Not Working

```
Error: Buttons don't respond / No data loading
Solution:
1. Open browser console (F12) and check for errors
2. Verify AJAX URL is correct: console.log(url)
3. Check controller method exists
4. Verify JSON response format: echo json_encode($response)
5. Check for PHP errors in response
```

### URL Routing Issues

```
Error: 404 on module URLs
Solution:
1. Check .htaccess in root directory
2. Enable mod_rewrite: sudo a2enmod rewrite
3. Allow .htaccess override in Apache config:
   <Directory /var/www/html>
       AllowOverride All
   </Directory>
4. Restart Apache: sudo service apache2 restart
```

### DataTables Errors

```
Error: "DataTables warning: table id=datatabel"
Solution:
1. Check AJAX endpoint returns valid JSON
2. Verify column count matches in view
3. Check server-side processing method exists
4. Enable DataTables debugging: $.fn.dataTable.ext.errMode = 'throw';
```

---

## API Reference (Internal)

### Shopping Cart Operations

```php
// CodeIgniter Cart library

// Add item to cart
$data = array(
    'id'      => 'product_code',
    'qty'     => 1,
    'price'   => 5000,
    'name'    => 'Product Name',
    'options' => array('stock' => 10)
);
$this->cart->insert($data);

// Get cart contents
$cart_items = $this->cart->contents();

// Remove item
$this->cart->remove($rowid);

// Update quantity
$this->cart->update(array('rowid' => $rowid, 'qty' => 2));

// Destroy cart
$this->cart->destroy();

// Get total
$this->cart->total();
```

### Common Helper Functions

```php
// URL helper (autoloaded)
site_url('stok/barang')           // Full URL with base_url
base_url('assets/img/logo.png')   // Base URL + path
redirect('transaksi/nota_penjualan') // Redirect to page

// Form helper (autoloaded)
form_open('controller/method')     // <form> with CSRF
form_input($data)                  // <input> element
form_dropdown($name, $options)     // <select> element

// Date helper (autoloaded)
now()                              // Current timestamp
mdate('%Y-%m-%d', $timestamp)      // Format date
```

### Database Query Patterns

```php
// SELECT
$this->db->select('*')
         ->from('tbl_brg')
         ->where('kd_brg', $kd)
         ->get()
         ->result();

// INSERT
$data = array('nm_brg' => 'Name', 'harga' => 1000);
$this->db->insert('tbl_brg', $data);

// UPDATE
$this->db->where('kd_brg', $kd)
         ->update('tbl_brg', $data);

// DELETE
$this->db->where('kd_brg', $kd)
         ->delete('tbl_brg');

// JOIN
$this->db->select('a.*, b.ket_satuan')
         ->from('tbl_brg a')
         ->join('tbl_satuan b', 'a.kd_satuan = b.kd_satuan')
         ->get()
         ->result();
```

---

## Glossary (Indonesian → English)

### Business Terms
- **Nota** = Receipt/Invoice
- **Penjualan** = Sales
- **Barang** = Product/Item
- **Stok** = Stock/Inventory
- **Satuan** = Unit (of measurement)
- **Pelanggan** = Customer
- **Transaksi** = Transaction
- **LUNAS** = Paid in full
- **BON** = Credit/Unpaid
- **Bayar** = Payment
- **Kembalian** = Change (money returned)
- **Jumlah** = Quantity/Amount
- **Harga** = Price
- **Total** = Total

### Technical Terms
- **Kode** = Code
- **Nama** = Name
- **Keterangan (ket)** = Description/Notes
- **Tanggal (tgl)** = Date
- **Simpan** = Save
- **Hapus** = Delete
- **Tambah** = Add
- **Edit** = Edit
- **Cetak** = Print
- **Pilih** = Select/Choose

### Database Fields
- **kd_brg** = Product code
- **nm_brg** = Product name
- **harga** = Price
- **stok_brg** = Product stock
- **kd_satuan** = Unit code
- **ket_brg** = Product description
- **kd_transaksi** = Transaction code
- **tgl_transaksi** = Transaction date

---

## Future Improvements

### High Priority (Security)
1. Implement user authentication and authorization
2. Fix SQL injection vulnerabilities (use prepared statements)
3. Add CSRF protection to all forms
4. Implement input validation and sanitization
5. Create secure database user (not root)
6. Add audit logging (who did what, when)

### Medium Priority (Features)
1. Customer management (tbl_pelanggan implementation)
2. Reports and analytics dashboard
3. Inventory alerts (low stock warnings)
4. Transaction history filtering and search
5. Export to PDF/Excel
6. Multi-user support with roles (admin, cashier)
7. Payment methods (cash, card, transfer)
8. Return/refund handling

### Low Priority (Enhancements)
1. Barcode scanning for product selection
2. Email receipt to customers
3. SMS notifications
4. Product categories and tags
5. Supplier management
6. Purchase order tracking
7. Profit margin calculation
8. Multi-currency support

### Technical Debt
1. Upgrade CodeIgniter to version 4.x
2. Migrate to PDO for database
3. Implement proper unit tests
4. Add code comments and documentation
5. Refactor inline JavaScript to separate files
6. Optimize database queries (add indexes)
7. Implement caching strategy
8. Add API endpoints for mobile app

---

## Quick Reference

### File Locations Cheat Sheet

```
🏠 Dashboard
   /application/nota/home/controllers/Home.php

📦 Product Management
   /application/nota/stok/controllers/Barang.php
   /application/nota/stok/models/Mod_brg.php
   /application/nota/stok/views/v_stok_barang.php

💰 Sales Transactions
   /application/nota/transaksi/controllers/Nota_penjualan.php
   /application/nota/transaksi/models/M_penjualan.php
   /application/nota/transaksi/views/v_nota_penjualan.php

🖨️ Receipt Printing
   /application/nota/transaksi/controllers/Cetak_Nota.php
   /application/nota/transaksi/views/v_detail_cetak.php

⚙️ Configuration
   /application/config/config.php
   /application/config/database.php
   /application/config/autoload.php
   /application/config/routes.php

🗄️ Database Schema
   /db/db_nota.sql

🎨 Assets
   /assets/admin_lte/    (AdminLTE theme)
   /assets/img/          (Images)
```

### URL Routes Quick Access

```
http://localhost/nota/                          → Dashboard
http://localhost/nota/stok/barang               → Product Management
http://localhost/nota/stok/c_service            → Service Management
http://localhost/nota/transaksi/nota_penjualan  → New Sale
http://localhost/nota/transaksi/nota_service    → New Service Order
http://localhost/nota/transaksi/cetak_nota      → Print Receipts
```

### Key Database Tables

```sql
-- Quick queries for common tasks

-- Check latest transactions
SELECT * FROM tbl_penjualan_header ORDER BY tgl_transaksi DESC LIMIT 10;

-- Check product stock
SELECT kd_brg, nm_brg, stok_brg FROM tbl_brg WHERE stok_brg < 10;

-- Transaction details
SELECT h.kd_transaksi, h.total, d.nm_brg, d.jumlah
FROM tbl_penjualan_header h
JOIN tbl_penjualan_detail d ON h.kd_transaksi = d.kd_transaksi
WHERE h.kd_transaksi = 'TP0001';

-- Unpaid transactions (BON)
SELECT * FROM tbl_penjualan_header WHERE status = 0;
```

---

## Contact & Support

### Original Developer
- **Business:** Beliang Net, Palangkaraya, Indonesia
- **Application:** Free to use and distribute (open source)

### For AI Assistants
- This CLAUDE.md file should be updated whenever:
  - New modules are added
  - Database schema changes
  - Major features are implemented
  - Security fixes are applied
  - Architecture patterns change

### Documentation
- Keep this file synchronized with code changes
- Add examples for new patterns introduced
- Document any workarounds or known issues
- Update version numbers and changelog

---

## Version History

**v1.1 FINAL** (Current)
- Added payment status selection (LUNAS/BON) for transactions
- Improved transaction workflow
- This CLAUDE.md created

**v1.0**
- Initial release
- Basic POS functionality
- Product and service management
- Receipt printing with barcode

---

## Notes for AI Assistants

### When Working on This Codebase:

1. **Always check security implications** - This code has known vulnerabilities
2. **Use Indonesian terms** for business logic (maintain consistency)
3. **Follow HMVC pattern** - Keep modules self-contained
4. **Test with real data** - Import db_nota.sql for realistic testing
5. **Check stock logic** - Critical for transaction integrity
6. **Verify cart operations** - Session-based, can be tricky
7. **Consider mobile users** - AdminLTE is responsive, maintain it
8. **Document in English** - Keep technical docs accessible
9. **Ask for clarification** - Indonesian terms may be ambiguous
10. **Update this file** - Keep CLAUDE.md current with changes

### Common Pitfalls:

- ❌ Don't break HMVC structure (keep modules isolated)
- ❌ Don't remove Indonesian business terms (they're intentional)
- ❌ Don't assume authentication exists (it doesn't)
- ❌ Don't trust user input (validation is minimal)
- ❌ Don't use raw SQL without sanitization (injection risk)
- ❌ Don't forget to update stock after transactions
- ❌ Don't hardcode values (use config or database)
- ❌ Don't remove barcode generation (business requirement)

### Best Practices:

- ✅ Read related model before modifying controller
- ✅ Test AJAX endpoints with browser console
- ✅ Check database after data operations
- ✅ Maintain consistent code style with existing code
- ✅ Add comments for complex business logic
- ✅ Verify DataTables integration after changes
- ✅ Test print layout on actual printer/PDF
- ✅ Keep this CLAUDE.md updated

---

**Last Updated:** 2025-12-23
**Document Version:** 1.0
**Codebase Version:** 1.1 FINAL
