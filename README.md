import 'package:flutter/material.dart';
import 'firestore_search.dart';

class SearchOperationPage extends StatefulWidget {
  const SearchOperationPage({super.key});

  @override
  State<SearchOperationPage> createState() => _SearchOperationPageState();
}

class _SearchOperationPageState extends State<SearchOperationPage> {
  final FirestoreSearch _firestoreSearch = FirestoreSearch();
  final TextEditingController _searchController = TextEditingController();
  List<Map<String, dynamic>> _items = [];
  List<Map<String, dynamic>> _filteredItems = [];
  bool _isSearching = false;
  String _result = '';

  @override
  void initState() {
    super.initState();
    _loadItems();
    _searchController.addListener(_onSearchChanged);
  }

  @override
  void dispose() {
    _searchController.dispose();
    super.dispose();
  }

  void _onSearchChanged() {
    setState(() {
      _isSearching = _searchController.text.isNotEmpty;
      if (_isSearching) {
        _filteredItems = _items.where((item) =>
          item['name'].toString().toLowerCase().contains(_searchController.text.toLowerCase())
        ).toList();
      }
    });
  }

  Future<void> _loadItems() async {
    try {
      final querySnapshot = await _firestoreSearch.getAllDocuments('packing_items');
      if (mounted) {
        setState(() {
          _items = querySnapshot.docs.map((doc) => {'id': doc.id, ...doc.data() as Map<String, dynamic>}).toList();
          _result = 'Loaded ${_items.length} items from your packing checklist';
        });
      }
    } catch (e) {
      setState(() {
        _result = 'Error loading items: $e';
        _items = [];
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Packing Checklist - Search Items'),
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
      ),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(16.0),
            child: Column(
              children: [
                TextField(
                  controller: _searchController,
                  decoration: const InputDecoration(
                    hintText: 'Search items...',
                    prefixIcon: Icon(Icons.search),
                    border: OutlineInputBorder(),
                  ),
                ),
                const SizedBox(height: 16),
                Text(
                  _result,
                  style: const TextStyle(fontSize: 16),
                  textAlign: TextAlign.center,
                ),
              ],
            ),
          ),
          Expanded(
            child: _items.isEmpty && !_isSearching
              ? const Center(
                  child: Column(
                    mainAxisAlignment: MainAxisAlignment.center,
                    children: [
                      Icon(Icons.search_off, size: 64, color: Colors.grey),
                      SizedBox(height: 16),
                      Text(
                        'No items to search',
                        style: TextStyle(fontSize: 18, color: Colors.grey),
                      ),
                      SizedBox(height: 8),
                      Text(
                        'Add some items first to search through them',
                        style: TextStyle(fontSize: 14, color: Colors.grey),
                        textAlign: TextAlign.center,
                      ),
                    ],
                  ),
                )
              : ListView.builder(
                  itemCount: _isSearching ? _filteredItems.length : _items.length,
                  itemBuilder: (context, index) {
                    final item = _isSearching ? _filteredItems[index] : _items[index];
                    return CheckboxListTile(
                      title: Text(item['name'] ?? 'Unnamed item'),
                      value: item['packed'] ?? false,
                      subtitle: _isSearching ? const Text('Found in search') : null,
                      onChanged: null, // Read-only in search view
                      secondary: Icon(
                        item['packed'] == true ? Icons.check_circle : Icons.circle_outlined,
                        color: item['packed'] == true ? Colors.green : Colors.grey,
                      ),
                    );
                  },
                ),
          ),
        ],
      ),
    );
  }
}
