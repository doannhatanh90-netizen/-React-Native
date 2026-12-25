link bai tap

https://snack.expo.dev/@doanmainhatanh/notebookapp

App.js: Quản lý giao diện và toàn bộ chức năng chính của ứng dụng.

```

import React, { useEffect, useState } from 'react';
import {
  View,
  Text,
  TextInput,
  TouchableOpacity,
  FlatList,
  StyleSheet,
  SafeAreaView,
  StatusBar,
  Modal,
  Alert,
  ScrollView,
  ActivityIndicator,
} from 'react-native';

import NoteCard from './components/NoteCard';

import {
  readNotes,
  saveNotes,
  backupNotes,
  restoreNotes,
} from './services/storage';

const CATEGORIES = [
  'Học tập',
  'Công việc',
  'Cá nhân',
  'Khác',
];

export default function App() {
  const [notes, setNotes] = useState([]);
  const [search, setSearch] = useState('');
  const [filter, setFilter] = useState('Tất cả');
  const [modal, setModal] = useState(false);
  const [editingId, setEditingId] = useState(null);
  const [title, setTitle] = useState('');
  const [content, setContent] = useState('');
  const [category, setCategory] = useState('Học tập');
  const [loading, setLoading] = useState(true);
  const [busy, setBusy] = useState(false);
  const [invalidFile, setInvalidFile] = useState(false);

  useEffect(() => {
    loadData();
  }, []);

  async function loadData() {
    try {
      const data = await readNotes();
      setNotes(data);
      setInvalidFile(false);
    } catch (error) {
      setInvalidFile(true);
      Alert.alert(
        'Lỗi dữ liệu',
        'Không thể đọc notes.json. Hãy khôi phục bản sao lưu hoặc đặt lại dữ liệu.'
      );
    } finally {
      setLoading(false);
    }
  }

  async function updateData(data) {
    await saveNotes(data);
    setNotes(data);
    setInvalidFile(false);
  }

  function openAdd() {
    if (invalidFile) {
      Alert.alert('Thông báo', 'Hãy khôi phục hoặc đặt lại dữ liệu trước.');
      return;
    }

    setEditingId(null);
    setTitle('');
    setContent('');
    setCategory('Học tập');
    setModal(true);
  }

  function openEdit(note) {
    setEditingId(note.id);
    setTitle(note.title);
    setContent(note.content);
    setCategory(note.category);
    setModal(true);
  }

  async function handleSave() {
    if (busy) return;

    if (!title.trim() || !content.trim()) {
      Alert.alert(
        'Thiếu thông tin',
        'Vui lòng nhập tiêu đề và nội dung.'
      );
      return;
    }

    const note = {
      id: editingId ||
        Date.now().toString() +
        Math.random().toString(36).slice(2, 6),
      title: title.trim(),
      content: content.trim(),
      category,
      updatedAt: new Date().toISOString(),
    };

    const newData = editingId
      ? notes.map(item => item.id === editingId ? note : item)
      : [note, ...notes];

    setBusy(true);

    try {
      await updateData(newData);
      setModal(false);

      Alert.alert(
        'Thành công',
        editingId
          ? 'Đã cập nhật ghi chú.'
          : 'Đã thêm ghi chú mới.'
      );
    } catch (error) {
      Alert.alert('Lỗi', error.message);
    } finally {
      setBusy(false);
    }
  }

  function handleDelete(id) {
    Alert.alert(
      'Xóa ghi chú',
      'Bạn có chắc chắn muốn xóa ghi chú này?',
      [
        { text: 'Hủy bỏ', style: 'cancel' },
        {
          text: 'Đồng ý',
          style: 'destructive',
          onPress: async () => {
            try {
              await updateData(
                notes.filter(item => item.id !== id)
              );
              Alert.alert('Thành công', 'Đã xóa ghi chú.');
            } catch (error) {
              Alert.alert('Lỗi', error.message);
            }
          },
        },
      ]
    );
  }

  async function handleBackup() {
    if (invalidFile) {
      Alert.alert('Lỗi', 'Dữ liệu hiện tại không hợp lệ.');
      return;
    }

    try {
      await backupNotes(notes);

      Alert.alert(
        'Sao lưu thành công',
        `Đã sao lưu ${notes.length} ghi chú vào backup_notes.json.`
      );
    } catch (error) {
      Alert.alert('Lỗi sao lưu', error.message);
    }
  }

  function handleRestore() {
    Alert.alert(
      'Khôi phục dữ liệu',
      'Dữ liệu hiện tại sẽ được thay thế bằng bản sao lưu.',
      [
        { text: 'Hủy bỏ', style: 'cancel' },
        {
          text: 'Khôi phục',
          onPress: async () => {
            try {
              const data = await restoreNotes();
              setNotes(data);
              setInvalidFile(false);
              setFilter('Tất cả');
              setSearch('');

              Alert.alert(
                'Khôi phục thành công',
                `Đã khôi phục ${data.length} ghi chú.`
              );
            } catch (error) {
              Alert.alert('Lỗi khôi phục', error.message);
            }
          },
        },
      ]
    );
  }

  function handleClear() {
    Alert.alert(
      'Xóa toàn bộ dữ liệu',
      'Tất cả ghi chú hiện tại sẽ bị xóa. Bản sao lưu vẫn được giữ nguyên.',
      [
        { text: 'Hủy bỏ', style: 'cancel' },
        {
          text: 'Xóa tất cả',
          style: 'destructive',
          onPress: async () => {
            try {
              await updateData([]);
              Alert.alert('Thành công', 'Đã xóa toàn bộ ghi chú.');
            } catch (error) {
              Alert.alert('Lỗi', error.message);
            }
          },
        },
      ]
    );
  }

  async function createSamples() {
    if (invalidFile) {
      Alert.alert('Lỗi', 'Hãy đặt lại hoặc khôi phục dữ liệu trước.');
      return;
    }

    const samples = [
      ['Ôn tập React Native', 'Tìm hiểu FlatList và State.', 'Học tập'],
      ['Bài tập Expo', 'Hoàn thành NotebookApp.', 'Học tập'],
      ['Học tiếng Anh', 'Học 20 từ vựng mới.', 'Học tập'],
      ['Kiểm tra dự án', 'Kiểm tra toàn bộ mã nguồn.', 'Công việc'],
      ['Báo cáo tiến độ', 'Hoàn thiện báo cáo tuần.', 'Công việc'],
      ['Lịch họp nhóm', 'Chuẩn bị nội dung cuộc họp.', 'Công việc'],
      ['Tập thể dục', 'Chạy bộ 30 phút mỗi ngày.', 'Cá nhân'],
      ['Mua sắm', 'Mua sách và đồ dùng học tập.', 'Cá nhân'],
      ['Kế hoạch cuối tuần', 'Dọn phòng và nghỉ ngơi.', 'Cá nhân'],
      ['Ý tưởng mới', 'Thiết kế ứng dụng quản lý thời gian.', 'Khác'],
    ];

    const data = samples.map((item, index) => ({
      id: Date.now().toString() + '-' + index,
      title: item[0],
      content: item[1],
      category: item[2],
      updatedAt: new Date().toISOString(),
    }));

    try {
      await updateData([...data, ...notes]);
      setFilter('Tất cả');
      setSearch('');
      Alert.alert('Thành công', 'Đã tạo 10 ghi chú mẫu.');
    } catch (error) {
      Alert.alert('Lỗi', error.message);
    }
  }

  const filteredNotes = notes.filter(note => {
    const keyword = search.trim().toLowerCase();

    const matchSearch = [
      note.id,
      note.title,
      note.content,
      note.category,
    ].some(value => value.toLowerCase().includes(keyword));

    const matchCategory =
      filter === 'Tất cả' || note.category === filter;

    return matchSearch && matchCategory;
  });

  if (loading) {
    return (
      <View style={styles.loading}>
        <ActivityIndicator size="large" color="#6366F1" />
        <Text>Đang tải dữ liệu...</Text>
      </View>
    );
  }

  return (
    <SafeAreaView style={styles.container}>
      <StatusBar barStyle="light-content" backgroundColor="#312E81" />

      <FlatList
        data={filteredNotes}
        keyExtractor={item => item.id}
        contentContainerStyle={styles.list}
        keyboardShouldPersistTaps="handled"
        renderItem={({ item }) => (
          <NoteCard
            note={item}
            onEdit={openEdit}
            onDelete={handleDelete}
          />
        )}
        ListHeaderComponent={
          <View>
            <View style={styles.hero}>
              <Text style={styles.brand}>NOTEBOOK APP</Text>
              <Text style={styles.heroTitle}>
                Sổ tay thông minh
              </Text>
              <Text style={styles.subtitle}>
                Lưu giữ mọi ý tưởng của bạn
              </Text>

              <Text style={styles.total}>{notes.length}</Text>
              <Text style={styles.subtitle}>Tổng số ghi chú</Text>

              <TouchableOpacity
                style={styles.addButton}
                onPress={openAdd}
              >
                <Text style={styles.addText}>＋ Thêm ghi chú</Text>
              </TouchableOpacity>
            </View>

            <Text style={styles.sectionTitle}>
              Thống kê danh mục
            </Text>

            <View style={styles.stats}>
              {CATEGORIES.map((item, index) => (
                <TouchableOpacity
                  key={item}
                  onPress={() => setFilter(item)}
                  style={[
                    styles.statCard,
                    {
                      backgroundColor: [
                        '#E0E7FF',
                        '#CFFAFE',
                        '#FCE7F3',
                        '#FFEDD5',
                      ][index],
                    },
                  ]}
                >
                  <Text style={styles.statNumber}>
                    {notes.filter(n => n.category === item).length}
                  </Text>
                  <Text style={styles.statLabel}>{item}</Text>
                </TouchableOpacity>
              ))}
            </View>

            <Text style={styles.sectionTitle}>
              Quản lý dữ liệu
            </Text>

            <View style={styles.tools}>
              <TouchableOpacity
                style={[styles.tool, { backgroundColor: '#059669' }]}
                onPress={handleBackup}
              >
                <Text style={styles.toolText}>↓ Sao lưu</Text>
              </TouchableOpacity>

              <TouchableOpacity
                style={[styles.tool, { backgroundColor: '#2563EB' }]}
                onPress={handleRestore}
              >
                <Text style={styles.toolText}>↻ Khôi phục</Text>
              </TouchableOpacity>

              <TouchableOpacity
                style={[styles.tool, { backgroundColor: '#DC2626' }]}
                onPress={handleClear}
              >
                <Text style={styles.toolText}>Xóa tất cả</Text>
              </TouchableOpacity>

              <TouchableOpacity
                style={[styles.tool, { backgroundColor: '#7C3AED' }]}
                onPress={createSamples}
              >
                <Text style={styles.toolText}>Tạo 10 ghi chú mẫu</Text>
              </TouchableOpacity>
            </View>

            <Text style={styles.sectionTitle}>
              Danh sách ghi chú
            </Text>

            <TextInput
              style={styles.search}
              placeholder="Tìm kiếm ghi chú..."
              placeholderTextColor="#94A3B8"
              value={search}
              onChangeText={setSearch}
            />

            <ScrollView
              horizontal
              showsHorizontalScrollIndicator={false}
              style={styles.filters}
            >
              {['Tất cả', ...CATEGORIES].map(item => (
                <TouchableOpacity
                  key={item}
                  onPress={() => setFilter(item)}
                  style={[
                    styles.chip,
                    filter === item && styles.activeChip,
                  ]}
                >
                  <Text
                    style={[
                      styles.chipText,
                      filter === item && { color: '#FFFFFF' },
                    ]}
                  >
                    {item}
                  </Text>
                </TouchableOpacity>
              ))}
            </ScrollView>

            <Text style={styles.result}>
              Hiển thị {filteredNotes.length} ghi chú
            </Text>
          </View>
        }
        ListEmptyComponent={
          <View style={styles.empty}>
            <Text style={{ fontSize: 44 }}>📝</Text>
            <Text style={styles.emptyText}>
              Không có ghi chú nào
            </Text>
          </View>
        }
      />

      <Modal
        visible={modal}
        animationType="slide"
        transparent
        onRequestClose={() => !busy && setModal(false)}
      >
        <View style={styles.overlay}>
          <View style={styles.modalBox}>
            <ScrollView keyboardShouldPersistTaps="handled">
              <Text style={styles.modalTitle}>
                {editingId ? 'Chỉnh sửa ghi chú' : 'Tạo ghi chú mới'}
              </Text>

              <Text style={styles.label}>Tiêu đề</Text>

              <TextInput
                style={styles.input}
                placeholder="Nhập tiêu đề"
                value={title}
                onChangeText={setTitle}
              />

              <Text style={styles.label}>Nội dung</Text>

              <TextInput
                style={[styles.input, styles.textarea]}
                placeholder="Nhập nội dung ghi chú"
                value={content}
                onChangeText={setContent}
                multiline
                textAlignVertical="top"
              />

              <Text style={styles.label}>Danh mục</Text>

              <View style={styles.categoryBox}>
                {CATEGORIES.map(item => (
                  <TouchableOpacity
                    key={item}
                    onPress={() => setCategory(item)}
                    style={[
                      styles.chip,
                      category === item && styles.activeChip,
                    ]}
                  >
                    <Text
                      style={[
                        styles.chipText,
                        category === item && { color: '#FFFFFF' },
                      ]}
                    >
                      {item}
                    </Text>
                  </TouchableOpacity>
                ))}
              </View>

              <TouchableOpacity
                style={styles.saveButton}
                onPress={handleSave}
                disabled={busy}
              >
                <Text style={styles.toolText}>
                  {busy ? 'Đang lưu...' : 'Lưu ghi chú'}
                </Text>
              </TouchableOpacity>

              <TouchableOpacity
                style={styles.cancelButton}
                disabled={busy}
                onPress={() => setModal(false)}
              >
                <Text style={styles.cancelText}>Hủy bỏ</Text>
              </TouchableOpacity>
            </ScrollView>
          </View>
        </View>
      </Modal>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#F1F5F9',
    paddingTop: 20,
  },
  loading: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    gap: 12,
  },
  list: {
    padding: 16,
    paddingBottom: 40,
  },
  hero: {
    backgroundColor: '#312E81',
    padding: 24,
    borderRadius: 25,
  },
  brand: {
    color: '#C7D2FE',
    fontSize: 12,
    fontWeight: 'bold',
    letterSpacing: 3,
  },
  heroTitle: {
    color: '#FFFFFF',
    fontSize: 28,
    fontWeight: 'bold',
    marginTop: 10,
  },
  subtitle: {
    color: '#C7D2FE',
    fontSize: 14,
    marginTop: 5,
  },
  total: {
    color: '#FFFFFF',
    fontSize: 52,
    fontWeight: 'bold',
    marginTop: 16,
  },
  addButton: {
    backgroundColor: '#FFFFFF',
    padding: 15,
    borderRadius: 14,
    marginTop: 20,
    alignItems: 'center',
  },
  addText: {
    color: '#4338CA',
    fontSize: 16,
    fontWeight: 'bold',
  },
  sectionTitle: {
    fontSize: 19,
    fontWeight: 'bold',
    color: '#1E293B',
    marginTop: 22,
    marginBottom: 12,
  },
  stats: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    gap: 10,
  },
  statCard: {
    width: '48%',
    borderRadius: 16,
    padding: 16,
  },
  statNumber: {
    fontSize: 30,
    fontWeight: 'bold',
    color: '#1E293B',
  },
  statLabel: {
    color: '#475569',
    fontSize: 14,
    marginTop: 5,
  },
  tools: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    gap: 10,
  },
  tool: {
    width: '48%',
    padding: 14,
    borderRadius: 12,
    alignItems: 'center',
    justifyContent: 'center',
  },
  toolText: {
    color: '#FFFFFF',
    fontWeight: 'bold',
    fontSize: 13,
    textAlign: 'center',
  },
  search: {
    backgroundColor: '#FFFFFF',
    borderRadius: 14,
    padding: 16,
    fontSize: 15,
    borderWidth: 1,
    borderColor: '#E2E8F0',
  },
  filters: {
    marginVertical: 14,
  },
  chip: {
    backgroundColor: '#E2E8F0',
    paddingHorizontal: 16,
    paddingVertical: 10,
    borderRadius: 20,
    marginRight: 8,
    marginBottom: 6,
  },
  activeChip: {
    backgroundColor: '#4F46E5',
  },
  chipText: {
    color: '#475569',
    fontWeight: 'bold',
    fontSize: 13,
  },
  result: {
    color: '#64748B',
    marginBottom: 12,
  },
  empty: {
    alignItems: 'center',
    padding: 35,
  },
  emptyText: {
    color: '#64748B',
    marginTop: 12,
    fontSize: 16,
  },
  overlay: {
    flex: 1,
    backgroundColor: 'rgba(15,23,42,0.6)',
    justifyContent: 'center',
    padding: 20,
  },
  modalBox: {
    backgroundColor: '#FFFFFF',
    borderRadius: 25,
    padding: 22,
    maxHeight: '90%',
  },
  modalTitle: {
    fontSize: 24,
    color: '#312E81',
    fontWeight: 'bold',
    marginBottom: 18,
  },
  label: {
    fontWeight: 'bold',
    color: '#334155',
    marginBottom: 8,
    marginTop: 10,
  },
  input: {
    borderWidth: 1,
    borderColor: '#CBD5E1',
    backgroundColor: '#F8FAFC',
    borderRadius: 12,
    padding: 13,
    fontSize: 16,
  },
  textarea: {
    height: 120,
  },
  categoryBox: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    marginVertical: 10,
  },
  saveButton: {
    backgroundColor: '#4F46E5',
    padding: 16,
    borderRadius: 12,
    marginTop: 12,
  },
  cancelButton: {
    alignItems: 'center',
    padding: 16,
  },
  cancelText: {
    color: '#64748B',
    fontWeight: 'bold',
  },
});

```

NoteCard.js: Component tái sử dụng để hiển thị thông tin từng ghi chú.

```

import React from 'react';
import {
  View,
  Text,
  StyleSheet,
  TouchableOpacity,
} from 'react-native';

const colors = {
  'Học tập': '#6366F1',
  'Công việc': '#0891B2',
  'Cá nhân': '#DB2777',
  'Khác': '#EA580C',
};

export default function NoteCard({ note, onEdit, onDelete }) {
  const color = colors[note.category] || '#64748B';

  return (
    <View style={[styles.card, { borderLeftColor: color }]}>
      <View style={styles.header}>
        <Text style={[styles.category, { color }]}>
          {note.category}
        </Text>
        <Text style={styles.code}>#{note.id}</Text>
      </View>

      <Text style={styles.title}>{note.title}</Text>
      <Text style={styles.content}>{note.content}</Text>

      <Text style={styles.date}>
        Cập nhật: {new Date(note.updatedAt).toLocaleString('vi-VN')}
      </Text>

      <View style={styles.actions}>
        <TouchableOpacity
          style={styles.edit}
          onPress={() => onEdit(note)}
        >
          <Text style={styles.editText}>✎ Chỉnh sửa</Text>
        </TouchableOpacity>

        <TouchableOpacity
          style={styles.delete}
          onPress={() => onDelete(note.id)}
        >
          <Text style={styles.deleteText}>Xóa ghi chú</Text>
        </TouchableOpacity>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: '#FFFFFF',
    padding: 16,
    borderRadius: 18,
    marginBottom: 14,
    borderLeftWidth: 5,
    elevation: 3,
    shadowColor: '#000',
    shadowOpacity: 0.06,
    shadowRadius: 8,
    shadowOffset: { width: 0, height: 3 },
  },
  header: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },
  category: {
    fontWeight: 'bold',
    fontSize: 13,
  },
  code: {
    color: '#94A3B8',
    fontSize: 10,
  },
  title: {
    fontSize: 19,
    fontWeight: 'bold',
    color: '#1E293B',
    marginVertical: 9,
  },
  content: {
    fontSize: 15,
    lineHeight: 23,
    color: '#475569',
  },
  date: {
    fontSize: 11,
    color: '#94A3B8',
    marginTop: 12,
  },
  actions: {
    flexDirection: 'row',
    gap: 10,
    marginTop: 14,
  },
  edit: {
    flex: 1,
    backgroundColor: '#EEF2FF',
    padding: 11,
    borderRadius: 10,
    alignItems: 'center',
  },
  delete: {
    flex: 1,
    backgroundColor: '#FEE2E2',
    padding: 11,
    borderRadius: 10,
    alignItems: 'center',
  },
  editText: {
    color: '#4F46E5',
    fontWeight: 'bold',
  },
  deleteText: {
    color: '#DC2626',
    fontWeight: 'bold',
  },
});

```

storage.js: Xử lý đọc, ghi, kiểm tra, sao lưu và khôi phục dữ liệu.

```

import * as FileSystem from 'expo-file-system/legacy';

const NOTES_FILE = FileSystem.documentDirectory + 'notes.json';
const BACKUP_FILE = FileSystem.documentDirectory + 'backup_notes.json';

function validateNotes(data) {
  return Array.isArray(data) && data.every(note =>
    note &&
    typeof note.id === 'string' &&
    typeof note.title === 'string' &&
    typeof note.content === 'string' &&
    typeof note.category === 'string' &&
    typeof note.updatedAt === 'string'
  );
}

export async function readNotes() {
  const info = await FileSystem.getInfoAsync(NOTES_FILE);

  if (!info.exists) {
    await saveNotes([]);
    return [];
  }

  const text = await FileSystem.readAsStringAsync(NOTES_FILE);
  const data = JSON.parse(text);

  if (!validateNotes(data)) {
    throw new Error('Dữ liệu ghi chú không hợp lệ.');
  }

  return data;
}

export async function saveNotes(notes) {
  if (!validateNotes(notes)) {
    throw new Error('Dữ liệu không hợp lệ.');
  }

  await FileSystem.writeAsStringAsync(
    NOTES_FILE,
    JSON.stringify(notes, null, 2)
  );
}

export async function backupNotes(notes) {
  if (!validateNotes(notes)) {
    throw new Error('Không thể sao lưu dữ liệu.');
  }

  await FileSystem.writeAsStringAsync(
    BACKUP_FILE,
    JSON.stringify(notes, null, 2)
  );
}

export async function restoreNotes() {
  const info = await FileSystem.getInfoAsync(BACKUP_FILE);

  if (!info.exists) {
    throw new Error('Chưa có bản sao lưu.');
  }

  const text = await FileSystem.readAsStringAsync(BACKUP_FILE);
  const data = JSON.parse(text);

  if (!validateNotes(data)) {
    throw new Error('Tệp sao lưu không hợp lệ.');
  }

  await saveNotes(data);
  return data;
}

```

notes.json: Lưu trữ danh sách ghi chú.

```
{
  "dependencies": {
    "expo-file-system": "~58.0.18",
    "@expo/vector-icons": "^15.0.2",
    "react-native-paper": "4.9.2",
    "expo-file-system/legacy": "~58.0.18"
  }
}
```

ket qua

<img width="419" height="761" alt="image" src="https://github.com/user-attachments/assets/801937e8-6e92-4d51-8e7e-46a88a396be4" />

<img width="418" height="757" alt="image" src="https://github.com/user-attachments/assets/bc4e7282-f159-4950-abdf-ccfb55a9be8c" />
