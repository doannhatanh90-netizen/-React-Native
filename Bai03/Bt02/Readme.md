link bai tap

https://snack.expo.dev/@doanmainhatanh/clipboardapp

1. Header.js
- Hiển thị biểu tượng, tiêu đề và mô tả ứng dụng ClipboardApp.
- Tạo phần đầu giao diện giúp người dùng nhận biết ứng dụng.
- Định dạng màu sắc, kích thước chữ và bố cục tiêu đề.

```
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

export default function Header() {
  return (
    <View style={styles.container}>
      <Text style={styles.icon}>📋</Text>
      <Text style={styles.title}>ClipboardApp</Text>
      <Text style={styles.subtitle}>
        Quản lý nội dung văn bản
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    alignItems: 'center',
    paddingVertical: 30,
  },
  icon: {
    fontSize: 48,
  },
  title: {
    fontSize: 32,
    fontWeight: 'bold',
    color: '#FFFFFF',
    marginTop: 10,
  },
  subtitle: {
    color: '#C4B5FD',
    fontSize: 16,
    marginTop: 8,
  },
});
```

2. TextEditor.js
- Tạo ô nhập nội dung văn bản bằng TextInput.
- Cho phép người dùng nhập và chỉnh sửa văn bản.
- Tự động cập nhật số ký tự bằng value.length.
- Nhận dữ liệu và hàm cập nhật thông qua props.

```
import React from 'react';
import {
  View,
  Text,
  TextInput,
  StyleSheet,
} from 'react-native';

export default function TextEditor({ value, onChange }) {
  return (
    <View style={styles.container}>
      <Text style={styles.label}>Nội dung văn bản</Text>

      <TextInput
        style={styles.input}
        placeholder="Nhập nội dung tại đây..."
        placeholderTextColor="#94A3B8"
        multiline
        value={value}
        onChangeText={onChange}
        textAlignVertical="top"
      />

      <Text style={styles.counter}>
        Số ký tự: {value.length}
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    backgroundColor: '#1E293B',
    padding: 18,
    borderRadius: 20,
    marginBottom: 20,
  },
  label: {
    color: '#FFFFFF',
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 12,
  },
  input: {
    backgroundColor: '#0F172A',
    color: '#FFFFFF',
    fontSize: 17,
    minHeight: 160,
    padding: 15,
    borderRadius: 12,
    borderWidth: 1,
    borderColor: '#6366F1',
  },
  counter: {
    color: '#A5B4FC',
    textAlign: 'right',
    marginTop: 12,
    fontSize: 15,
    fontWeight: 'bold',
  },
});
```

3. ActionButton.js
- Xây dựng component nút bấm có thể tái sử dụng.
- Hiển thị ba nút: Sao chép, Dán và Xóa.
- Nhận tên nút, biểu tượng, màu sắc và sự kiện onPress thông qua props.
- Giúp giảm trùng lặp mã nguồn.

```
import React from 'react';
import {
  TouchableOpacity,
  Text,
  StyleSheet,
} from 'react-native';

export default function ActionButton({
  title,
  icon,
  color,
  onPress,
}) {
  return (
    <TouchableOpacity
      style={[styles.button, { backgroundColor: color }]}
      onPress={onPress}
      activeOpacity={0.7}
    >
      <Text style={styles.icon}>{icon}</Text>
      <Text style={styles.title}>{title}</Text>
    </TouchableOpacity>
  );
}

const styles = StyleSheet.create({
  button: {
    flex: 1,
    paddingVertical: 16,
    borderRadius: 15,
    alignItems: 'center',
    marginHorizontal: 4,
  },
  icon: {
    fontSize: 25,
    marginBottom: 6,
  },
  title: {
    color: '#FFFFFF',
    fontSize: 15,
    fontWeight: 'bold',
  },
});
```

4. ResultCard.js
- Hiển thị kết quả sau mỗi thao tác của người dùng.
- Hiển thị nội dung được dán từ Clipboard.
- Thông báo trạng thái thành công hoặc lỗi.
- Tự động cập nhật giao diện khi dữ liệu thay đổi.

```
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

export default function ResultCard({ message, content }) {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>📌 Kết quả thao tác</Text>

      <Text style={styles.message}>{message}</Text>

      <View style={styles.contentBox}>
        <Text style={styles.label}>
          Nội dung được dán:
        </Text>

        <Text style={styles.content}>
          {content || 'Chưa có nội dung được dán.'}
        </Text>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    backgroundColor: '#1E293B',
    padding: 20,
    borderRadius: 20,
    marginTop: 25,
  },
  title: {
    color: '#FFFFFF',
    fontSize: 19,
    fontWeight: 'bold',
    marginBottom: 12,
  },
  message: {
    color: '#34D399',
    fontSize: 16,
    marginBottom: 15,
  },
  contentBox: {
    backgroundColor: '#0F172A',
    padding: 15,
    borderRadius: 12,
  },
  label: {
    color: '#A5B4FC',
    fontWeight: 'bold',
    marginBottom: 8,
  },
  content: {
    color: '#FFFFFF',
    fontSize: 16,
  },
});
```

App.js
là component chính, chịu trách nhiệm điều khiển toàn bộ hoạt động của ứng dụng.
- Import và kết nối các component con.
- Sử dụng useState để quản lý nội dung văn bản, nội dung được dán và thông báo.
- Sử dụng Clipboard.setStringAsync() để sao chép văn bản.
- Sử dụng Clipboard.getStringAsync() để dán văn bản.
- Xử lý chức năng xóa nội dung.
- Sử dụng Keyboard.dismiss() để tự động ẩn bàn phím.
- Kiểm tra trường hợp người dùng chưa nhập nội dung.
- Sử dụng Alert.alert() để hiển thị thông báo.
- Truyền dữ liệu và sự kiện đến các component thông qua props.
- Tổ chức bố cục và định dạng giao diện tổng thể.

```
import React, { useState } from 'react';

import {
  View,
  Text,
  StyleSheet,
  SafeAreaView,
  ScrollView,
  Keyboard,
  Alert,
  StatusBar,
} from 'react-native';

import * as Clipboard from 'expo-clipboard';

import Header from './components/Header';
import TextEditor from './components/TextEditor';
import ActionButton from './components/ActionButton';
import ResultCard from './components/ResultCard';

export default function App() {
  const [text, setText] = useState('');
  const [pastedText, setPastedText] = useState('');
  const [message, setMessage] = useState(
    'Đang chờ thao tác...'
  );

  // Sao chép nội dung
  const handleCopy = async () => {
    if (!text.trim()) {
      setMessage('Bạn chưa nhập nội dung!');
      Alert.alert(
        'Thông báo',
        'Vui lòng nhập nội dung trước khi sao chép.'
      );
      return;
    }

    try {
      await Clipboard.setStringAsync(text);

      Keyboard.dismiss();

      setMessage('Sao chép nội dung thành công!');

      Alert.alert(
        'Thành công',
        'Nội dung đã được sao chép.'
      );
    } catch (error) {
      setMessage('Không thể sao chép nội dung.');
    }
  };

  // Dán nội dung từ Clipboard
  const handlePaste = async () => {
    try {
      const content = await Clipboard.getStringAsync();

      if (!content) {
        setMessage('Clipboard chưa có nội dung!');

        Alert.alert(
          'Thông báo',
          'Clipboard đang trống.'
        );
        return;
      }

      setText(content);
      setPastedText(content);
      setMessage('Dán nội dung thành công!');
    } catch (error) {
      setMessage('Không thể đọc nội dung Clipboard.');
    }
  };

  // Xóa nội dung
  const handleClear = () => {
    setText('');
    setPastedText('');
    Keyboard.dismiss();
    setMessage('Đã xóa nội dung thành công!');
  };

  return (
    <SafeAreaView style={styles.container}>
      <StatusBar
        barStyle="light-content"
        backgroundColor="#0F172A"
      />

      <ScrollView
        contentContainerStyle={styles.body}
        keyboardShouldPersistTaps="handled"
      >
        <Header />

        <TextEditor
          value={text}
          onChange={setText}
        />

        <View style={styles.buttonRow}>
          <ActionButton
            title="Sao chép"
            icon="📋"
            color="#6366F1"
            onPress={handleCopy}
          />

          <ActionButton
            title="Dán"
            icon="📥"
            color="#059669"
            onPress={handlePaste}
          />

          <ActionButton
            title="Xóa"
            icon="🗑️"
            color="#DC2626"
            onPress={handleClear}
          />
        </View>

        <ResultCard
          message={message}
          content={pastedText}
        />

        <Text style={styles.footer}>
          Đoàn Mai Nhật Anh
        </Text>

        <Text style={styles.footerSub}>
          React Native • Bai03 • Bt02
        </Text>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#0F172A',
  },
  body: {
    padding: 18,
    paddingBottom: 35,
  },
  buttonRow: {
    flexDirection: 'row',
    justifyContent: 'space-between',
  },
  footer: {
    color: '#C4B5FD',
    fontSize: 17,
    fontWeight: 'bold',
    textAlign: 'center',
    marginTop: 35,
  },
  footerSub: {
    color: '#64748B',
    fontSize: 13,
    textAlign: 'center',
    marginTop: 7,
  },
});
```

ket qua 

<img width="399" height="755" alt="image" src="https://github.com/user-attachments/assets/842e01ba-c911-4332-8de8-68314a3090d7" />

<img width="398" height="757" alt="image" src="https://github.com/user-attachments/assets/62245a00-0030-43e6-ad73-67de04e9f4b0" />

<img width="401" height="755" alt="image" src="https://github.com/user-attachments/assets/ce8f3a77-50ff-44d3-82b1-51e4817a259b" />

<img width="402" height="755" alt="image" src="https://github.com/user-attachments/assets/b1c72d7e-70cb-4c3d-8c29-778793301669" />
