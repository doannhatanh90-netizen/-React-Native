@ Tên bài nộp:MyApp_V2
  
@Link ứng dụng Expo:https://snack.expo.dev/@doanmainhatanh/myapp_v2
  
App.js
```
import React, { useState } from 'react';
import { View, StyleSheet } from 'react-native';
import Header from './components/Header';
import TaskList from './components/TaskList';
import AddTask from './components/AddTask';

export default function App() {
  const [netList, setNetList] = useState([
    'Máy VIP 01 (RTX 4060): 15.000đ/giờ',
    'Máy VIP 02 (RTX 4060): 15.000đ/giờ',
    'Máy Thường 05: 10.000đ/giờ',
    'Combo Đêm (22h - 6h): 45.000đ',
    'Nước Sting + Mì trứng: 25.000đ'
  ]);

  const handleAddItem = (newItem) => {
    setNetList((prevList) => [...prevList, newItem]);
  };

  return (
    <View style="{styles.container}">
      <Header/>
      <TaskList netItems="{netList}"/>
      <AddTask onAddItem="{handleAddItem}"/>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#0f172a',
  },
});
```

Header.js
```
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

export default function Header() {
  return (
    <View style="{styles.header}">
      <Text style="{styles.title}">CYBER NET - ĐOÀN MAI NHẬT ANH</Text>
      <Text style="{styles.subtitle}">Bảng giá máy & dịch vụ quán net</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  header: {
    paddingTop: 48,
    paddingBottom: 16,
    paddingHorizontal: 16,
    backgroundColor: '#1e293b',
    borderBottomWidth: 1,
    borderBottomColor: '#38bdf8',
  },
  title: {
    color: '#38bdf8',
    fontSize: 19,
    fontWeight: 'bold',
  },
  subtitle: {
    color: '#cbd5e1',
    fontSize: 13,
    marginTop: 4,
  },
});
```

TaskList.js
```
import React from 'react';
import { FlatList, View, Text, StyleSheet } from 'react-native';

export default function TaskList({ netItems = [] }) {
  return (
    <FlatList data="{netItems}" keyExtractor="{(item,"> `${item}-${index}`}
      contentContainerStyle={styles.list}
      renderItem={({ item }) => (
        <View style="{styles.item}">
          <Text style="{styles.itemText}">{item}</Text>
        </View>
      )}
    />
  );
}

const styles = StyleSheet.create({
  list: {
    padding: 16,
  },
  item: {
    paddingVertical: 14,
    paddingHorizontal: 16,
    backgroundColor: '#1e293b',
    borderRadius: 10,
    marginBottom: 10,
    borderLeftWidth: 4,
    borderLeftColor: '#38bdf8',
  },
  itemText: {
    fontSize: 15,
    color: '#f8fafc',
    fontWeight: '500',
  },
});
```

AddTask.js
```
import React, { useState } from 'react';
import { View, TextInput, TouchableOpacity, Text, StyleSheet } from 'react-native';

export default function AddTask({ onAddItem }) {
  const [text, setText] = useState('');

  const handleSubmit = () => {
    const trimmed = text.trim();
    if (!trimmed) return;
    onAddItem(trimmed);
    setText('');
  };

  return (
    <View style="{styles.container}">
      <TextInput onChangeText="{setText}" placeholder="VD: Máy Thi Đấu 01: 20.000đ/giờ" placeholderTextColor="#94a3b8" style="{styles.input}" value="{text}"/>
      <TouchableOpacity onPress="{handleSubmit}" style="{styles.button}">
        <Text style="{styles.buttonText}">Thêm</Text>
      </TouchableOpacity>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flexDirection: 'row',
    padding: 16,
    borderTopWidth: 1,
    borderColor: '#334155',
    backgroundColor: '#1e293b',
    gap: 8,
  },
  input: {
    flex: 1,
    borderWidth: 1,
    borderColor: '#475569',
    backgroundColor: '#0f172a',
    color: '#f8fafc',
    borderRadius: 8,
    paddingHorizontal: 12,
    paddingVertical: 10,
    fontSize: 14,
  },
  button: {
    backgroundColor: '#0284c7',
    paddingHorizontal: 18,
    justifyContent: 'center',
    borderRadius: 8,
  },
  buttonText: {
    color: '#ffffff',
    fontWeight: 'bold',
    fontSize: 15,
  },
});
```

Kết quả hiển thị

<img width="429" height="770" alt="image" src="https://github.com/user-attachments/assets/cebe0646-1af4-4503-8446-d27bea6863d3" />
