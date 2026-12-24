link bai tap

https://snack.expo.dev/@doanmainhatanh/allertapp

AppHeader.js
- Hiển thị tiêu đề ứng dụng AllertApp.
- Hiển thị biểu tượng thông báo và tên sinh viên Đoàn Mai Nhật Anh.
- Thiết kế phần đầu giao diện với màu sắc, kích thước chữ và bố cục.
- Giúp giao diện ứng dụng đẹp mắt và dễ nhận diện.

```
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

export default function AppHeader() {
  return (
    <View style={styles.header}>
      <Text style={styles.icon}>🔔</Text>
      <Text style={styles.title}>AllertApp</Text>
      <Text style={styles.subtitle}>
        QUẢN LÝ THÔNG BÁO
      </Text>
      <Text style={styles.name}>
        Đoàn Mai Nhật Anh
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  header: {
    backgroundColor: '#7548E8',
    borderRadius: 24,
    padding: 25,
    alignItems: 'center',
    marginBottom: 25,
  },
  icon: {
    fontSize: 38,
  },
  title: {
    fontSize: 34,
    fontWeight: 'bold',
    color: '#FFFFFF',
    marginTop: 8,
  },
  subtitle: {
    color: '#E9DFFF',
    fontSize: 13,
    letterSpacing: 2,
    marginTop: 5,
  },
  name: {
    color: '#FFFFFF',
    fontSize: 17,
    marginTop: 12,
    fontWeight: '600',
  },
});
```

ActionButton.js
- Xây dựng component nút bấm có thể tái sử dụng.
- Hiển thị ba nút chức năng: Lưu thông tin, Xóa dữ liệu và Thoát.
- Sử dụng props để nhận tiêu đề, biểu tượng, màu sắc và sự kiện.
- Sử dụng Pressable để xử lý thao tác nhấn nút.
- Tạo hiệu ứng thay đổi kích thước và độ mờ khi người dùng nhấn nút.
- Giúp giảm sự trùng lặp mã nguồn.

```
import React from 'react';
import {
  Pressable,
  Text,
  View,
  StyleSheet,
} from 'react-native';

export default function ActionButton({
  title,
  description,
  icon,
  color,
  onPress,
}) {
  return (
    <Pressable
      onPress={onPress}
      style={({ pressed }) => [
        styles.button,
        { backgroundColor: color },
        pressed && styles.pressed,
      ]}
    >
      <View style={styles.iconBox}>
        <Text style={styles.icon}>{icon}</Text>
      </View>

      <View style={styles.content}>
        <Text style={styles.title}>{title}</Text>
        <Text style={styles.description}>
          {description}
        </Text>
      </View>

      <Text style={styles.arrow}>›</Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  button: {
    flexDirection: 'row',
    alignItems: 'center',
    padding: 15,
    borderRadius: 18,
    marginBottom: 14,
    minHeight: 80,
  },
  pressed: {
    opacity: 0.7,
    transform: [{ scale: 0.97 }],
  },
  iconBox: {
    backgroundColor: '#FFFFFF30',
    width: 48,
    height: 48,
    borderRadius: 14,
    alignItems: 'center',
    justifyContent: 'center',
  },
  icon: {
    fontSize: 25,
    color: '#FFFFFF',
  },
  content: {
    flex: 1,
    marginLeft: 14,
  },
  title: {
    color: '#FFFFFF',
    fontSize: 19,
    fontWeight: 'bold',
  },
  description: {
    color: '#FFFFFF',
    fontSize: 12,
    marginTop: 5,
  },
  arrow: {
    color: '#FFFFFF',
    fontSize: 30,
  },
});
```

ResultCard.js
- Hiển thị kết quả lựa chọn của người dùng.
- Nhận nội dung và màu sắc thông qua props.
- Tự động cập nhật nội dung khi trạng thái thay đổi.
- Hiển thị màu xanh khi lưu thành công, màu đỏ khi xóa hoặc kết thúc phiên làm việc, màu vàng khi hủy xóa.
- Giúp người dùng dễ dàng nhận biết kết quả thao tác.

```
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

export default function ResultCard({ result, color }) {
  return (
    <View style={[styles.card, { borderColor: color }]}>
      <Text style={styles.title}>
        KẾT QUẢ THAO TÁC
      </Text>

      <View style={styles.row}>
        <View
          style={[styles.dot, { backgroundColor: color }]}
        />
        <Text style={[styles.result, { color }]}>
          {result}
        </Text>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: '#242442',
    borderWidth: 1,
    borderRadius: 18,
    padding: 20,
    marginTop: 12,
  },
  title: {
    fontSize: 13,
    fontWeight: 'bold',
    color: '#B9A8FF',
    marginBottom: 15,
    letterSpacing: 1,
  },
  row: {
    flexDirection: 'row',
    alignItems: 'center',
  },
  dot: {
    width: 10,
    height: 10,
    borderRadius: 5,
    marginRight: 10,
  },
  result: {
    flex: 1,
    fontSize: 17,
    fontWeight: '600',
  },
});
```

App.js
- Import và kết hợp các component AppHeader, ActionButton và ResultCard.
- Sử dụng useState để quản lý trạng thái và kết quả thao tác.
- Sử dụng Alert.alert() để hiển thị hộp thoại thông báo và xác nhận trên điện thoại.
- Xử lý chức năng lưu thông tin và hiển thị thông báo thành công.
- Xử lý chức năng xóa dữ liệu với hai lựa chọn Đồng ý và Hủy bỏ.
- Xử lý chức năng xác nhận kết thúc phiên làm việc.
- Cập nhật nội dung và màu sắc kết quả trên giao diện.
- Cho phép người dùng bắt đầu lại phiên làm việc.
- Sử dụng StyleSheet để thiết kế bố cục tổng thể.
- Sử dụng Platform để hỗ trợ hoạt động trên Android, iOS và Web.

```
import React, { useState } from 'react';
import {
  View,
  Text,
  StyleSheet,
  Alert,
  ScrollView,
  SafeAreaView,
  StatusBar,
  Platform,
} from 'react-native';

import AppHeader from './components/AppHeader';
import ActionButton from './components/ActionButton';
import ResultCard from './components/ResultCard';

export default function App() {
  const [result, setResult] = useState(
    'Chưa có thao tác nào'
  );

  const [color, setColor] = useState('#C4B5FD');
  const [ended, setEnded] = useState(false);

  const updateResult = (message, newColor) => {
    setResult(message);
    setColor(newColor);
  };

  // CHỨC NĂNG LƯU THÔNG TIN
  const handleSave = () => {
    updateResult(
      'Đã lưu thông tin thành công!',
      '#4ADE80'
    );

    if (Platform.OS === 'web') {
      window.alert('Lưu thông tin thành công!');
      return;
    }

    Alert.alert(
      'Thành công',
      'Lưu thông tin thành công!',
      [{ text: 'OK' }]
    );
  };

  // CHỨC NĂNG XÓA DỮ LIỆU
  const handleDelete = () => {
    const confirmDelete = () => {
      updateResult(
        'Đã xóa dữ liệu thành công!',
        '#FB7185'
      );
    };

    const cancelDelete = () => {
      updateResult(
        'Đã hủy thao tác xóa dữ liệu.',
        '#FBBF24'
      );
    };

    if (Platform.OS === 'web') {
      window.confirm('Bạn có muốn xóa dữ liệu không?')
        ? confirmDelete()
        : cancelDelete();
      return;
    }

    Alert.alert(
      'Xác nhận xóa',
      'Bạn có chắc chắn muốn xóa dữ liệu không?',
      [
        {
          text: 'Hủy bỏ',
          style: 'cancel',
          onPress: cancelDelete,
        },
        {
          text: 'Đồng ý',
          style: 'destructive',
          onPress: confirmDelete,
        },
      ],
      { cancelable: false }
    );
  };

  // CHỨC NĂNG THOÁT
  const handleExit = () => {
    const confirmExit = () => {
      updateResult(
        'Đã kết thúc phiên làm việc.',
        '#FB7185'
      );
      setEnded(true);
    };

    const cancelExit = () => {
      updateResult(
        'Tiếp tục phiên làm việc.',
        '#60A5FA'
      );
    };

    if (Platform.OS === 'web') {
      window.confirm('Bạn muốn kết thúc phiên làm việc?')
        ? confirmExit()
        : cancelExit();
      return;
    }

    Alert.alert(
      'Xác nhận thoát',
      'Bạn có muốn kết thúc phiên làm việc không?',
      [
        {
          text: 'Hủy bỏ',
          style: 'cancel',
          onPress: cancelExit,
        },
        {
          text: 'Đồng ý',
          onPress: confirmExit,
        },
      ],
      { cancelable: false }
    );
  };

  const handleRestart = () => {
    setEnded(false);
    updateResult(
      'Đã bắt đầu phiên làm việc mới.',
      '#4ADE80'
    );
  };

  return (
    <SafeAreaView style={styles.container}>
      <StatusBar
        barStyle="light-content"
        backgroundColor="#11132E"
      />

      <ScrollView
        contentContainerStyle={styles.content}
      >
        <AppHeader />

        <Text style={styles.sectionTitle}>
          CHỨC NĂNG
        </Text>

        {!ended ? (
          <View>
            <ActionButton
              title="Lưu thông tin"
              description="Lưu dữ liệu thành công"
              icon="✓"
              color="#15976B"
              onPress={handleSave}
            />

            <ActionButton
              title="Xóa dữ liệu"
              description="Xác nhận trước khi xóa"
              icon="✕"
              color="#DC415B"
              onPress={handleDelete}
            />

            <ActionButton
              title="Thoát"
              description="Kết thúc phiên làm việc"
              icon="↪"
              color="#D28B27"
              onPress={handleExit}
            />
          </View>
        ) : (
          <ActionButton
            title="Bắt đầu lại"
            description="Tạo phiên làm việc mới"
            icon="↻"
            color="#7548E8"
            onPress={handleRestart}
          />
        )}

        <ResultCard result={result} color={color} />

        <Text style={styles.footer}>
          REACT NATIVE • BÀI 03 - BT01
        </Text>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#11132E',
    paddingTop:
      Platform.OS === 'android'
        ? StatusBar.currentHeight
        : 0,
  },
  content: {
    padding: 20,
    paddingTop: 25,
    paddingBottom: 30,
  },
  sectionTitle: {
    color: '#B9A8FF',
    fontSize: 14,
    fontWeight: 'bold',
    letterSpacing: 2,
    marginBottom: 15,
  },
  footer: {
    color: '#8B86AC',
    fontSize: 11,
    textAlign: 'center',
    marginTop: 30,
    letterSpacing: 1,
  },
});
```

ket qua

<img width="399" height="755" alt="image" src="https://github.com/user-attachments/assets/622f7ab2-0a00-43f7-a973-cfea8622c27c" />

<img width="403" height="758" alt="image" src="https://github.com/user-attachments/assets/47b28a8e-6c38-49f6-927e-d19332c0272a" />

<img width="401" height="760" alt="image" src="https://github.com/user-attachments/assets/e5687b07-aff2-47af-8645-ec4bb9d656f8" />

<img width="417" height="756" alt="image" src="https://github.com/user-attachments/assets/f7a66337-208d-48ec-834c-fac3bf94239c" />
