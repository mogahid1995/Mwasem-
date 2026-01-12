import 'dart:io';
import 'package:flutter/material.dart';
import 'package:image_picker/image_picker.dart';
import 'package:path_provider/path_provider.dart';
import 'package:sqflite/sqflite.dart';
import 'package:path/path.dart';
import 'package:qr_flutter/qr_flutter.dart';
import 'package:flutter/rendering.dart';
import 'dart:ui' as ui;

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  final database = openDatabase(
    join(await getDatabasesPath(), 'mawasim.db'),
    onCreate: (db, version) async {
      await db.execute(
          'CREATE TABLE users(id INTEGER PRIMARY KEY, username TEXT, password TEXT, role TEXT, active INTEGER)');
      await db.execute(
          'CREATE TABLE categories(id INTEGER PRIMARY KEY, name TEXT, active INTEGER)');
      await db.execute(
          'CREATE TABLE products(id INTEGER PRIMARY KEY, name TEXT, price REAL, categoryId INTEGER, active INTEGER, isFavorite INTEGER)');
      await db.execute(
          'CREATE TABLE inventory(id INTEGER PRIMARY KEY, productId INTEGER, quantity_in REAL, remaining_quantity REAL, buy_price REAL, total_paid REAL, notes TEXT)');
      await db.execute(
          'CREATE TABLE sales(id INTEGER PRIMARY KEY, productId INTEGER, quantity REAL, price REAL, paymentType TEXT, cashierId INTEGER, notes TEXT, receiptImage TEXT)');
    },
    version: 1,
  );

  runApp(MawasimApp(database: database));
}

/* ================= APP ================= */
class MawasimApp extends StatelessWidget {
  final Future<Database> database;
  MawasimApp({required this.database});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'مواسم',
      theme: ThemeData(
        fontFamily: 'Arial',
        primaryColor: Colors.brown,
        scaffoldBackgroundColor: Colors.white,
      ),
      home: LoginPage(database: database),
    );
  }
}

/* ================= LOGIN ================= */
class LoginPage extends StatelessWidget {
  final Future<Database> database;
  LoginPage({required this.database});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Column(mainAxisAlignment: MainAxisAlignment.center, children: [
          ElevatedButton(
            style: ElevatedButton.styleFrom(
                backgroundColor: Colors.brown, padding: EdgeInsets.all(16)),
            child: Text('دخول المدير', style: TextStyle(fontSize: 18)),
            onPressed: () {
              Navigator.push(
                context,
                MaterialPageRoute(
                    builder: (_) => ManagerHome(database: database)),
              );
            },
          ),
          SizedBox(height: 20),
          ElevatedButton(
            style: ElevatedButton.styleFrom(
                backgroundColor: Colors.brown, padding: EdgeInsets.all(16)),
            child: Text('دخول الكاشير', style: TextStyle(fontSize: 18)),
            onPressed: () {
              Navigator.push(
                context,
                MaterialPageRoute(
                    builder: (_) => CashierPage(database: database)),
              );
            },
          ),
        ]),
      ),
    );
  }
}

/* ================= MANAGER ================= */
class ManagerHome extends StatelessWidget {
  final Future<Database> database;
  ManagerHome({required this.database});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('مواسم - المدير')),
      body: ListView(
        children: [
          ListTile(
            title: Text('إدارة الأصناف والمجموعات'),
            onTap: () {},
          ),
          ListTile(
            title: Text('المبيعات اليومية والتقارير'),
            onTap: () {},
          ),
          ListTile(
            title: Text('إدارة المستودع'),
            onTap: () {},
          ),
        ],
      ),
    );
  }
}

/* ================= CASHIER ================= */
class CashierPage extends StatefulWidget {
  final Future<Database> database;
  CashierPage({required this.database});

  @override
  _CashierPageState createState() => _CashierPageState();
}

class _CashierPageState extends State<CashierPage> {
  double quantity = 0.5;
  String payment = 'كاش';
  File? receipt;
  GlobalKey _receiptKey = GlobalKey();

  Future pickReceipt() async {
    final picker = ImagePicker();
    final image = await picker.pickImage(source: ImageSource.camera);
    if (image != null) {
      setState(() {
        receipt = File(image.path);
      });
    }
  }

  Future<void> saveReceiptAsImage() async {
    try {
      RenderRepaintBoundary boundary =
          _receiptKey.currentContext!.findRenderObject() as RenderRepaintBoundary;
      ui.Image image = await boundary.toImage(pixelRatio: 3.0);
      ByteData? byteData =
          await image.toByteData(format: ui.ImageByteFormat.png);
      final pngBytes = byteData!.buffer.asUint8List();

      final directory = await getApplicationDocumentsDirectory();
      final file = File('${directory.path}/receipt_${DateTime.now().millisecondsSinceEpoch}.png');
      await file.writeAsBytes(pngBytes);
      ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('تم حفظ الفاتورة كصورة')));
    } catch (e) {
      print(e);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('الكاشير')),
      body: Padding(
        padding: EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text('الأصناف المفضلة:', style: TextStyle(fontSize: 18)),
            Wrap(
              spacing: 10,
              children: [
                Chip(label: Text('باسطة')),
                Chip(label: Text('كيك')),
                Chip(label: Text('بسكويت')),
              ],
            ),
            SizedBox(height: 20),
            Text('كمية بالوزن (كجم):', style: TextStyle(fontSize: 18)),
            Row(
              children: [
                IconButton(
                    icon: Icon(Icons.remove),
                    onPressed: () {
                      if (quantity > 0.1)
                        setState(() => quantity -= 0.1);
                    }),
                Text(quantity.toStringAsFixed(2)),
                IconButton(
                    icon: Icon(Icons.add),
                    onPressed: () {
                      setState(() => quantity += 0.1);
                    }),
              ],
            ),
            SizedBox(height: 20),
            DropdownButton<String>(
              value: payment,
              items: ['كاش', 'بنكك', 'أوكاش', 'فوري']
                  .map((e) => DropdownMenuItem(value: e, child: Text(e)))
                  .toList(),
              onChanged: (v) => setState(() => payment = v!),
            ),
            SizedBox(height: 20),
            ElevatedButton(
              onPressed: pickReceipt,
              child: Text('تصوير إشعار الدفع'),
            ),
            if (receipt != null)
              Image.file(receipt!, height: 100, width: 100, fit: BoxFit.cover),
            SizedBox(height: 20),
            RepaintBoundary(
              key: _receiptKey,
              child: Container(
                color: Colors.white,
                padding: EdgeInsets.all(16),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text('شعار مواسم هنا', style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold)),
                    Text('اسم الكاشير: John Doe'),
                    Text('توقيع المدير: مدير'),
                    Text('الصنف: باسطة'),
                    Text('الكمية: $quantity كجم'),
                    Text('طريقة الدفع: $payment'),
                    QrImage(data: 'فاتورة رقم ${DateTime.now().millisecondsSinceEpoch}', size: 100),
                  ],
                ),
              ),
            ),
            Spacer(),
            ElevatedButton(
              onPressed: saveReceiptAsImage,
              child: Center(child: Text('إتمام البيع وحفظ الفاتورة')),
            )
          ],
        ),
      ),
    );
  }
}
