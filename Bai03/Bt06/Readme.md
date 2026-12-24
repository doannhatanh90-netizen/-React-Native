link bai tap

https://snack.expo.dev/@doanmainhatanh/offlinenoteapp

App.js	

Quản lý giao diện chính, danh sách ghi chú, thêm, sửa, xóa, tìm kiếm và phân loại ghi chú.

```
import React, { useState, useEffect, useRef } from 'react';

import {
  View,
  Text,
  TextInput,
  TouchableOpacity,
  StyleSheet,
  FlatList,
  ScrollView,
  AppState,
  Alert,
  Keyboard,
  Platform,
  ActivityIndicator,
} from 'react-native';

import { StatusBar } from 'expo-status-bar';
import * as Clipboard from 'expo-clipboard';

import NoteCard from './components/NoteCard';
import NoteEditor from './components/NoteEditor';

import {
  saveNotes,
  loadNotes,
  saveDraft,
  loadDraft,
  clearDraft,
} from './services/storage';

const categories = [
  'Tất cả',
  'Học tập',
  'Cá nhân',
  'Công việc',
  'Khác',
  'Quan trọng',
];

const emptyDraft = () => ({
  id: null,
  title: '',
  content: '',
  category: 'Học tập',
  important: false,
});

export default function App() {
  const [notes, setNotes] = useState([]);
  const [search, setSearch] = useState('');
  const [filter, setFilter] = useState('Tất cả');
  const [draft, setDraft] = useState(emptyDraft());
  const [editorVisible, setEditorVisible] = useState(false);
  const [hasDraft, setHasDraft] = useState(false);
  const [loading, setLoading] = useState(true);

  const draftRef = useRef(null);
  const editorRef = useRef(false);
  const notesRef = useRef([]);
  const queueRef = useRef(Promise.resolve());
  const savingRef = useRef(false);

  const enqueue = (task) => {
    const result = queueRef.current.then(task);
    queueRef.current = result.catch(() => {});
    return result;
  };

  const showError = () => {
    Alert.alert('Lỗi', 'Không thể lưu dữ liệu trên thiết bị.');
  };

  useEffect(() => {
    let mounted = true;

    const initialize = async () => {
      try {
        const savedNotes = await loadNotes();
        const savedDraft = await loadDraft();

        if (!mounted) return;

        notesRef.current = savedNotes;
        setNotes(savedNotes);

        if (savedDraft) {
          draftRef.current = savedDraft;
          setDraft(savedDraft);
          setHasDraft(true);
          editorRef.current = true;
          setEditorVisible(true);
        }
      } catch {
        Alert.alert('Lỗi', 'Không thể đọc dữ liệu đã lưu.');
      } finally {
        if (mounted) setLoading(false);
      }
    };

    initialize();

    const subscription = AppState.addEventListener(
      'change',
      (nextState) => {
        if (
          nextState === 'background' ||
          nextState === 'inactive'
        ) {
          if (editorRef.current && draftRef.current) {
            const snapshot = { ...draftRef.current };
            enqueue(() => saveDraft(snapshot)).catch(showError);
          }
        }
      }
    );

    return () => {
      mounted = false;
      subscription.remove();
    };
  }, []);

  const updateNotes = async (nextNotes) => {
    await enqueue(() => saveNotes(nextNotes));
    notesRef.current = nextNotes;
    setNotes(nextNotes);
  };

  const changeDraft = (nextDraft) => {
    draftRef.current = nextDraft;
    setDraft(nextDraft);
    setHasDraft(true);

    enqueue(() => saveDraft(nextDraft)).catch(showError);
  };

  const openEditor = (note = null) => {
    Keyboard.dismiss();

    const nextDraft = note ? { ...note } : emptyDraft();

    const open = () => {
      changeDraft(nextDraft);
      editorRef.current = true;
      setEditorVisible(true);
    };

    if (hasDraft) {
      Alert.alert(
        'Bản nháp đang tồn tại',
        'Bạn muốn tiếp tục bản nháp hay soạn ghi chú khác?',
        [
          { text: 'Hủy', style: 'cancel' },
          {
            text: 'Tiếp tục bản nháp',
            onPress: resumeDraft,
          },
          {
            text: 'Soạn ghi chú khác',
            style: 'destructive',
            onPress: open,
          },
        ]
      );
    } else {
      open();
    }
  };

  const resumeDraft = () => {
    if (!draftRef.current) return;

    setDraft(draftRef.current);
    editorRef.current = true;
    setEditorVisible(true);
  };

  const closeEditor = () => {
    Keyboard.dismiss();
    editorRef.current = false;
    setEditorVisible(false);
  };

  const discardDraft = () => {
    Alert.alert(
      'Xóa bản nháp',
      'Bạn có chắc muốn bỏ nội dung đang soạn?',
      [
        { text: 'Hủy bỏ', style: 'cancel' },
        {
          text: 'Đồng ý',
          style: 'destructive',
          onPress: async () => {
            try {
              await enqueue(clearDraft);
              draftRef.current = null;
              setHasDraft(false);
              setDraft(emptyDraft());
            } catch {
              showError();
            }
          },
        },
      ]
    );
  };

  const handleSave = async () => {
    if (savingRef.current) return;

    const current = draftRef.current;

    if (!current || !current.title.trim()) {
      Alert.alert('Thông báo', 'Vui lòng nhập tiêu đề ghi chú.');
      return;
    }

    savingRef.current = true;
    Keyboard.dismiss();

    try {
      const note = {
        ...current,
        id: current.id || Date.now().toString(),
        title: current.title.trim(),
        updatedAt: new Date().toISOString(),
      };

      const exists = notesRef.current.some(
        (item) => item.id === note.id
      );

      const nextNotes = exists
        ? notesRef.current.map((item) =>
            item.id === note.id ? note : item
          )
        : [note, ...notesRef.current];

      await updateNotes(nextNotes);

      editorRef.current = false;
      await enqueue(clearDraft);

      draftRef.current = null;
      setDraft(emptyDraft());
      setHasDraft(false);
      setEditorVisible(false);
      setFilter('Tất cả');
      setSearch('');

      Alert.alert('Thành công', 'Đã lưu ghi chú ngoại tuyến!');
    } catch {
      showError();
    } finally {
      savingRef.current = false;
    }
  };

  const handleDelete = (id) => {
    Alert.alert(
      'Xác nhận xóa',
      'Bạn có chắc chắn muốn xóa ghi chú này không?',
      [
        { text: 'Hủy bỏ', style: 'cancel' },
        {
          text: 'Đồng ý',
          style: 'destructive',
          onPress: async () => {
            try {
              await updateNotes(
                notesRef.current.filter((note) => note.id !== id)
              );

              if (draftRef.current?.id === id) {
                await enqueue(clearDraft);
                draftRef.current = null;
                setHasDraft(false);
                setDraft(emptyDraft());
              }
            } catch {
              showError();
            }
          },
        },
      ]
    );
  };

  const handleImportant = async (id) => {
    try {
      await updateNotes(
        notesRef.current.map((note) =>
          note.id === id
            ? { ...note, important: !note.important }
            : note
        )
      );
    } catch {
      showError();
    }
  };

  const handleCopy = async (content) => {
    try {
      await Clipboard.setStringAsync(content);

      Alert.alert(
        'Thành công',
        'Đã sao chép nội dung vào Clipboard.'
      );
    } catch {
      Alert.alert('Lỗi', 'Không thể sao chép nội dung.');
    }
  };

  const importantCount = notes.filter(
    (note) => note.important
  ).length;

  const filteredNotes = notes
    .filter((note) => {
      const keyword = search.trim().toLowerCase();

      const matchSearch =
        note.title.toLowerCase().includes(keyword) ||
        note.content.toLowerCase().includes(keyword);

      const matchCategory =
        filter === 'Tất cả' ||
        (filter === 'Quan trọng'
          ? note.important
          : note.category === filter);

      return matchSearch && matchCategory;
    })
    .sort(
      (a, b) =>
        Number(b.important) - Number(a.important) ||
        new Date(b.updatedAt) - new Date(a.updatedAt)
    );

  if (loading) {
    return (
      <View style={styles.loading}>
        <StatusBar style="light" />
        <ActivityIndicator size="large" color="#A78BFA" />
        <Text style={styles.subtitle}>Đang tải ghi chú...</Text>
      </View>
    );
  }

  return (
    <View style={styles.container}>
      <StatusBar style="light" />

      <View style={styles.header}>
        <View style={{ flex: 1 }}>
          <Text style={styles.brand}>OFFLINE NOTE</Text>
          <Text style={styles.subtitle}>
            Không gian ghi chú của Nhật Anh
          </Text>
        </View>

        <View style={styles.avatar}>
          <Text style={styles.avatarText}>NA</Text>
        </View>
      </View>

      <View style={styles.banner}>
        <Text style={styles.bannerTitle}>GHI NHỚ MỌI Ý TƯỞNG</Text>

        <Text style={styles.bannerText}>
          Sáng tạo không giới hạn
        </Text>

        <Text style={styles.offline}>
          ● Hoạt động ngoại tuyến
        </Text>

        <View style={styles.stats}>
          <View style={styles.statItem}>
            <Text style={styles.statNumber}>{notes.length}</Text>
            <Text style={styles.statLabel}>Tổng ghi chú</Text>
          </View>

          <View style={styles.statItem}>
            <Text style={[styles.statNumber, { color: '#FBBF24' }]}>
              {importantCount} ★
            </Text>
            <Text style={styles.statLabel}>Quan trọng</Text>
          </View>
        </View>
      </View>

      {hasDraft && (
        <View style={styles.draftBanner}>
          <TouchableOpacity
            style={{ flex: 1 }}
            onPress={resumeDraft}
          >
            <Text style={styles.draftText}>
              📝 Tiếp tục bản nháp
            </Text>
          </TouchableOpacity>

          <TouchableOpacity onPress={discardDraft}>
            <Text style={{ color: '#FB7185' }}>Bỏ nháp</Text>
          </TouchableOpacity>
        </View>
      )}

      <TextInput
        style={styles.search}
        placeholder="🔍 Tìm kiếm ghi chú..."
        placeholderTextColor="#94A3B8"
        value={search}
        onChangeText={setSearch}
        returnKeyType="search"
        onSubmitEditing={Keyboard.dismiss}
      />

      <View>
        <ScrollView
          horizontal
          showsHorizontalScrollIndicator={false}
          contentContainerStyle={styles.filters}
        >
          {categories.map((category) => (
            <TouchableOpacity
              key={category}
              style={[
                styles.filter,
                filter === category && styles.filterActive,
              ]}
              onPress={() => {
                setFilter(category);
                Keyboard.dismiss();
              }}
            >
              <Text style={styles.filterText}>{category}</Text>
            </TouchableOpacity>
          ))}
        </ScrollView>
      </View>

      <View style={styles.listHeader}>
        <Text style={styles.listTitle}>Ghi chú của tôi</Text>

        <Text style={styles.count}>
          {filteredNotes.length} ghi chú
        </Text>
      </View>

      <Text style={styles.swipeHint}>
        ← Vuốt trái để xóa | Vuốt phải để đánh dấu →
      </Text>

      <FlatList
        data={filteredNotes}
        keyExtractor={(item) => item.id}
        keyboardShouldPersistTaps="handled"
        showsVerticalScrollIndicator={false}
        contentContainerStyle={{ paddingBottom: 20 }}
        renderItem={({ item }) => (
          <NoteCard
            note={item}
            onEdit={openEditor}
            onDelete={handleDelete}
            onImportant={handleImportant}
            onCopy={handleCopy}
          />
        )}
        ListEmptyComponent={
          <View style={styles.empty}>
            <Text style={styles.emptyIcon}>📝</Text>
            <Text style={styles.emptyTitle}>
              {search || filter !== 'Tất cả'
                ? 'Không tìm thấy ghi chú'
                : 'Chưa có ghi chú nào'}
            </Text>

            <Text style={styles.subtitle}>
              Hãy tạo ghi chú mới để lưu lại ý tưởng của bạn.
            </Text>
          </View>
        }
      />

      <TouchableOpacity
        style={styles.addButton}
        onPress={() => openEditor()}
      >
        <Text style={styles.addText}>＋ Thêm ghi chú mới</Text>
      </TouchableOpacity>

      <Text style={styles.footer}>
        OfflineNoteApp • Đoàn Mai Nhật Anh
      </Text>

      <NoteEditor
        visible={editorVisible}
        draft={draft}
        onChange={changeDraft}
        onSave={handleSave}
        onClose={closeEditor}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#0B1020',
    paddingHorizontal: 18,
    paddingTop: Platform.OS === 'ios' ? 60 : 40,
    paddingBottom: Platform.OS === 'ios' ? 25 : 12,
  },
  loading: {
    flex: 1,
    backgroundColor: '#0B1020',
    justifyContent: 'center',
    alignItems: 'center',
    gap: 15,
  },
  header: {
    flexDirection: 'row',
    alignItems: 'center',
    marginBottom: 20,
  },
  brand: {
    color: '#C4B5FD',
    fontSize: 27,
    fontWeight: '900',
    letterSpacing: 1,
  },
  subtitle: {
    color: '#94A3B8',
    fontSize: 12,
    lineHeight: 20,
  },
  avatar: {
    width: 46,
    height: 46,
    borderRadius: 23,
    backgroundColor: '#7C3AED',
    justifyContent: 'center',
    alignItems: 'center',
  },
  avatarText: {
    color: '#FFFFFF',
    fontSize: 17,
    fontWeight: 'bold',
  },
  banner: {
    backgroundColor: '#39246B',
    borderRadius: 22,
    padding: 18,
    marginBottom: 18,
    borderWidth: 1,
    borderColor: '#7953C5',
  },
  bannerTitle: {
    color: '#DDD6FE',
    fontSize: 10,
    letterSpacing: 2,
    fontWeight: 'bold',
  },
  bannerText: {
    color: '#FFFFFF',
    fontSize: 23,
    fontWeight: 'bold',
    marginTop: 6,
  },
  offline: {
    color: '#6EE7B7',
    fontSize: 12,
    marginTop: 8,
  },
  stats: {
    flexDirection: 'row',
    marginTop: 16,
    gap: 12,
  },
  statItem: {
    flex: 1,
    backgroundColor: '#FFFFFF15',
    padding: 12,
    borderRadius: 14,
  },
  statNumber: {
    color: '#FFFFFF',
    fontSize: 29,
    fontWeight: 'bold',
  },
  statLabel: {
    color: '#DDD6FE',
    fontSize: 12,
  },
  draftBanner: {
    backgroundColor: '#27213D',
    padding: 12,
    borderRadius: 12,
    marginBottom: 12,
    flexDirection: 'row',
  },
  draftText: {
    color: '#C4B5FD',
    fontWeight: 'bold',
  },
  search: {
    backgroundColor: '#191D30',
    color: '#FFFFFF',
    borderRadius: 15,
    padding: 15,
    fontSize: 15,
    borderWidth: 1,
    borderColor: '#30364A',
  },
  filters: {
    paddingVertical: 15,
    gap: 8,
  },
  filter: {
    backgroundColor: '#242A3D',
    paddingHorizontal: 15,
    paddingVertical: 10,
    borderRadius: 12,
  },
  filterActive: {
    backgroundColor: '#7C3AED',
  },
  filterText: {
    color: '#FFFFFF',
    fontWeight: 'bold',
    fontSize: 12,
  },
  listHeader: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },
  listTitle: {
    color: '#FFFFFF',
    fontSize: 20,
    fontWeight: 'bold',
  },
  count: {
    color: '#A78BFA',
    fontSize: 12,
  },
  swipeHint: {
    color: '#94A3B8',
    fontSize: 10,
    marginVertical: 12,
  },
  empty: {
    alignItems: 'center',
    paddingVertical: 35,
  },
  emptyIcon: {
    fontSize: 50,
  },
  emptyTitle: {
    color: '#FFFFFF',
    fontSize: 18,
    fontWeight: 'bold',
    marginVertical: 12,
  },
  addButton: {
    backgroundColor: '#7C3AED',
    padding: 17,
    borderRadius: 16,
    alignItems: 'center',
    marginTop: 10,
  },
  addText: {
    color: '#FFFFFF',
    fontSize: 17,
    fontWeight: 'bold',
  },
  footer: {
    color: '#64748B',
    textAlign: 'center',
    fontSize: 11,
    marginTop: 12,
  },
});

```

NoteCard.js

Hiển thị từng ghi chú, xử lý thao tác vuốt trái để xóa, vuốt phải để đánh dấu quan trọng.

```

import React, { useRef } from 'react';
import {
  View,
  Text,
  TouchableOpacity,
  StyleSheet,
  Animated,
  PanResponder,
} from 'react-native';

export default function NoteCard({
  note,
  onEdit,
  onDelete,
  onImportant,
  onCopy,
}) {
  const pan = useRef(new Animated.Value(0)).current;

  const responder = PanResponder.create({
    onMoveShouldSetPanResponder: (_, gesture) =>
      Math.abs(gesture.dx) > 12 &&
      Math.abs(gesture.dx) > Math.abs(gesture.dy),

    onPanResponderMove: (_, gesture) => {
      pan.setValue(gesture.dx);
    },

    onPanResponderRelease: (_, gesture) => {
      Animated.spring(pan, {
        toValue: 0,
        useNativeDriver: true,
      }).start();

      if (gesture.dx < -90) {
        onDelete(note.id);
      } else if (gesture.dx > 90) {
        onImportant(note.id);
      }
    },

    onPanResponderTerminate: () => {
      Animated.spring(pan, {
        toValue: 0,
        useNativeDriver: true,
      }).start();
    },
  });

  const colors = {
    'Học tập': '#A78BFA',
    'Cá nhân': '#34D399',
    'Công việc': '#60A5FA',
    'Khác': '#F472B6',
  };

  const color = colors[note.category] || '#A78BFA';

  return (
    <View style={styles.wrapper}>
      <View style={styles.swipeBackground}>
        <Text style={styles.swipeText}>★ Quan trọng</Text>
        <Text style={styles.swipeText}>Xóa 🗑</Text>
      </View>

      <Animated.View
        {...responder.panHandlers}
        style={[
          styles.card,
          {
            borderLeftColor: color,
            transform: [{ translateX: pan }],
          },
        ]}
      >
        <TouchableOpacity onPress={() => onEdit(note)}>
          <View style={styles.header}>
            <Text style={styles.title} numberOfLines={1}>
              {note.title}
            </Text>

            <TouchableOpacity
              onPress={() => onImportant(note.id)}
            >
              <Text style={styles.star}>
                {note.important ? '★' : '☆'}
              </Text>
            </TouchableOpacity>
          </View>

          <Text style={styles.content} numberOfLines={3}>
            {note.content || 'Chưa có nội dung'}
          </Text>

          <View style={styles.footer}>
            <Text style={[styles.category, { color }]}>
              {note.category}
            </Text>

            <Text style={styles.date}>
              {new Date(note.updatedAt).toLocaleDateString('vi-VN')}
            </Text>
          </View>
        </TouchableOpacity>

        <View style={styles.actions}>
          <TouchableOpacity
            style={styles.button}
            onPress={() => onCopy(note.content)}
          >
            <Text style={styles.buttonText}>📋 Sao chép</Text>
          </TouchableOpacity>

          <TouchableOpacity
            style={styles.button}
            onPress={() => onEdit(note)}
          >
            <Text style={styles.buttonText}>✏️ Sửa</Text>
          </TouchableOpacity>

          <TouchableOpacity
            style={styles.button}
            onPress={() => onDelete(note.id)}
          >
            <Text style={{ color: '#FB7185', fontWeight: 'bold' }}>
              🗑 Xóa
            </Text>
          </TouchableOpacity>
        </View>
      </Animated.View>
    </View>
  );
}

const styles = StyleSheet.create({
  wrapper: {
    marginBottom: 14,
    borderRadius: 18,
    overflow: 'hidden',
  },
  swipeBackground: {
    ...StyleSheet.absoluteFillObject,
    backgroundColor: '#6D28D9',
    flexDirection: 'row',
    alignItems: 'center',
    justifyContent: 'space-between',
    paddingHorizontal: 15,
  },
  swipeText: {
    color: '#FFFFFF',
    fontWeight: 'bold',
  },
  card: {
    backgroundColor: '#191D30',
    borderRadius: 18,
    borderLeftWidth: 5,
    padding: 16,
  },
  header: {
    flexDirection: 'row',
    alignItems: 'center',
  },
  title: {
    flex: 1,
    color: '#FFFFFF',
    fontSize: 19,
    fontWeight: 'bold',
  },
  star: {
    color: '#FBBF24',
    fontSize: 28,
    paddingLeft: 12,
  },
  content: {
    color: '#CBD5E1',
    fontSize: 15,
    lineHeight: 23,
    marginVertical: 12,
  },
  footer: {
    flexDirection: 'row',
    justifyContent: 'space-between',
  },
  category: {
    fontWeight: 'bold',
    fontSize: 13,
  },
  date: {
    color: '#94A3B8',
    fontSize: 12,
  },
  actions: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    borderTopWidth: 1,
    borderTopColor: '#30364A',
    marginTop: 14,
    paddingTop: 12,
  },
  button: {
    paddingVertical: 5,
    paddingHorizontal: 3,
  },
  buttonText: {
    color: '#C4B5FD',
    fontWeight: 'bold',
    fontSize: 13,
  },
});

```

NoteEditor.js

Cung cấp giao diện soạn thảo, chỉnh sửa, phân loại và dán nội dung ghi chú.

```
import React from 'react';
import {
  View,
  Text,
  TextInput,
  TouchableOpacity,
  StyleSheet,
  Modal,
  ScrollView,
  KeyboardAvoidingView,
  Platform,
  Keyboard,
  Alert,
} from 'react-native';

import * as Clipboard from 'expo-clipboard';

const categories = ['Học tập', 'Cá nhân', 'Công việc', 'Khác'];

export default function NoteEditor({
  visible,
  draft,
  onChange,
  onSave,
  onClose,
}) {
  if (!draft) return null;

  const pasteContent = async () => {
    try {
      const text = await Clipboard.getStringAsync();

      if (!text) {
        Alert.alert('Thông báo', 'Clipboard chưa có nội dung.');
        return;
      }

      onChange({
        ...draft,
        content: draft.content
          ? draft.content + '\n' + text
          : text,
      });
    } catch {
      Alert.alert('Lỗi', 'Không thể đọc Clipboard.');
    }
  };

  return (
    <Modal
      visible={visible}
      animationType="slide"
      onRequestClose={onClose}
    >
      <KeyboardAvoidingView
        style={styles.container}
        behavior={Platform.OS === 'ios' ? 'padding' : undefined}
      >
        <ScrollView keyboardShouldPersistTaps="handled">
          <View style={styles.header}>
            <TouchableOpacity onPress={onClose}>
              <Text style={styles.back}>‹ Quay lại</Text>
            </TouchableOpacity>

            <Text style={styles.status}>● Bản nháp tự lưu</Text>
          </View>

          <Text style={styles.heading}>
            {draft.id ? 'Sửa ghi chú' : 'Ghi chú mới'}
          </Text>

          <Text style={styles.label}>Tiêu đề ghi chú</Text>

          <TextInput
            style={styles.input}
            placeholder="Nhập tiêu đề..."
            placeholderTextColor="#64748B"
            value={draft.title}
            onChangeText={(title) => onChange({ ...draft, title })}
          />

          <Text style={styles.label}>Phân loại</Text>

          <View style={styles.categories}>
            {categories.map((category) => (
              <TouchableOpacity
                key={category}
                style={[
                  styles.category,
                  draft.category === category && styles.selected,
                ]}
                onPress={() => onChange({ ...draft, category })}
              >
                <Text style={styles.categoryText}>{category}</Text>
              </TouchableOpacity>
            ))}
          </View>

          <View style={styles.contentHeader}>
            <Text style={styles.label}>Nội dung ghi chú</Text>

            <TouchableOpacity onPress={pasteContent}>
              <Text style={styles.paste}>📋 Dán nội dung</Text>
            </TouchableOpacity>
          </View>

          <TextInput
            style={[styles.input, styles.content]}
            multiline
            textAlignVertical="top"
            placeholder="Viết những điều bạn muốn ghi nhớ..."
            placeholderTextColor="#64748B"
            value={draft.content}
            onChangeText={(content) =>
              onChange({ ...draft, content })
            }
          />

          <Text style={styles.counter}>
            {draft.content.length} ký tự
          </Text>

          <TouchableOpacity
            style={styles.important}
            onPress={() =>
              onChange({
                ...draft,
                important: !draft.important,
              })
            }
          >
            <Text style={styles.importantText}>
              {draft.important ? '★' : '☆'} Đánh dấu quan trọng
            </Text>
          </TouchableOpacity>

          <TouchableOpacity
            style={styles.save}
            onPress={() => {
              Keyboard.dismiss();
              onSave();
            }}
          >
            <Text style={styles.saveText}>✓ Lưu ghi chú</Text>
          </TouchableOpacity>

          <Text style={styles.hint}>
            Nội dung đang soạn được tự động lưu trên thiết bị.
          </Text>
        </ScrollView>
      </KeyboardAvoidingView>
    </Modal>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#0B1020',
    paddingHorizontal: 20,
    paddingTop: Platform.OS === 'ios' ? 65 : 40,
  },
  header: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },
  back: {
    color: '#C4B5FD',
    fontSize: 17,
    fontWeight: 'bold',
  },
  status: {
    color: '#34D399',
    fontSize: 11,
  },
  heading: {
    fontSize: 32,
    fontWeight: 'bold',
    color: '#FFFFFF',
    marginVertical: 25,
  },
  label: {
    color: '#CBD5E1',
    fontWeight: 'bold',
    fontSize: 15,
    marginBottom: 10,
    marginTop: 10,
  },
  input: {
    backgroundColor: '#191D30',
    color: '#FFFFFF',
    borderRadius: 15,
    borderWidth: 1,
    borderColor: '#343B53',
    padding: 16,
    fontSize: 17,
    marginBottom: 15,
  },
  categories: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    gap: 8,
    marginBottom: 15,
  },
  category: {
    backgroundColor: '#252B40',
    padding: 12,
    borderRadius: 12,
  },
  selected: {
    backgroundColor: '#7C3AED',
  },
  categoryText: {
    color: '#FFFFFF',
    fontWeight: 'bold',
  },
  contentHeader: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },
  paste: {
    color: '#A78BFA',
    fontWeight: 'bold',
  },
  content: {
    minHeight: 220,
    lineHeight: 25,
  },
  counter: {
    color: '#94A3B8',
    textAlign: 'right',
  },
  important: {
    backgroundColor: '#292439',
    padding: 16,
    borderRadius: 14,
    marginVertical: 20,
  },
  importantText: {
    color: '#FBBF24',
    fontSize: 17,
    fontWeight: 'bold',
  },
  save: {
    backgroundColor: '#7C3AED',
    borderRadius: 15,
    padding: 18,
    alignItems: 'center',
  },
  saveText: {
    color: '#FFFFFF',
    fontSize: 18,
    fontWeight: 'bold',
  },
  hint: {
    color: '#94A3B8',
    textAlign: 'center',
    marginVertical: 20,
    fontSize: 12,
  },
});

```

storage.js	

Quản lý lưu trữ và khôi phục ghi chú, bản nháp trên thiết bị.

```

import AsyncStorage from '@react-native-async-storage/async-storage';

const NOTES_KEY = 'offline_notes_v1';
const DRAFT_KEY = 'offline_draft_v1';

export const saveNotes = async (notes) => {
  await AsyncStorage.setItem(NOTES_KEY, JSON.stringify(notes));
};

export const loadNotes = async () => {
  const data = await AsyncStorage.getItem(NOTES_KEY);
  return data ? JSON.parse(data) : [];
};

export const saveDraft = async (draft) => {
  await AsyncStorage.setItem(DRAFT_KEY, JSON.stringify(draft));
};

export const loadDraft = async () => {
  const data = await AsyncStorage.getItem(DRAFT_KEY);
  return data ? JSON.parse(data) : null;
};

export const clearDraft = async () => {
  await AsyncStorage.removeItem(DRAFT_KEY);
};

```

package.json	

Khai báo các thư viện cần thiết để ứng dụng hoạt động.

```
{
  "dependencies": {
    "expo-status-bar": "~3.0.9",
    "expo-clipboard": "~8.0.8",
    "@react-native-async-storage/async-storage": "2.2.0"
  }
}
```

ket qua

<img width="417" height="753" alt="image" src="https://github.com/user-attachments/assets/ed676a24-8779-4906-80dc-750721c4aa56" />

<img width="420" height="760" alt="image" src="https://github.com/user-attachments/assets/987ee6d6-0110-4381-b23e-b64953a459ec" />

<img width="417" height="760" alt="image" src="https://github.com/user-attachments/assets/fabb9b5b-59a0-49c3-94e7-0a7eb834b1c8" />
