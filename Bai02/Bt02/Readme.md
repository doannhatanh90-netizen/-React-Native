@Tên bài nộp: LearningApp

@Link Expo: https://snack.expo.dev/@doanmainhatanh/-learningapp

App.js
```
import React, { useState } from 'react';
import { View, Text, ScrollView, StyleSheet } from 'react-native';
import Header from './components/Header';
import StatCard from './components/StatCard';
import CourseCard from './components/CourseCard';
import BottomMenu from './components/BottomMenu';

export default function App() {
  const [activeTab, setActiveTab] = useState('Home');

  const studentInfo = {
    greeting: 'Chào buổi chiều, quay lại học tập nhé!',
    name: 'Đoàn Mai Nhật Anh',
    studentId: 'SV-CNTT-01',
    major: 'Công nghệ thông tin',
  };

  const stats = [
    { id: 's1', label: 'Khóa học', value: '4', accentColor: '#2563eb' },
    { id: 's2', label: 'Đã hoàn thành', value: '18 bài', accentColor: '#059669' },
    { id: 's3', label: 'Tiến độ', value: '75%', accentColor: '#d97706' },
  ];

  const courses = [
    {
      id: 'c1',
      title: 'Lập trình React Native',
      instructor: 'ThS. Nguyễn Minh',
      progress: '80%',
      status: 'Đang học',
    },
    {
      id: 'c2',
      title: 'Cấu trúc dữ liệu & Giải thuật',
      instructor: 'TS. Trần Quốc',
      progress: '100%',
      status: 'Hoàn thành',
    },
    {
      id: 'c3',
      title: 'Cơ sở dữ liệu',
      instructor: 'ThS. Lê Thu Hà',
      progress: '60%',
      status: 'Đang học',
    },
  ];

  return (
    <View style={styles.screen}>
      <Header
        greeting={studentInfo.greeting}
        name={studentInfo.name}
        studentId={studentInfo.studentId}
        major={studentInfo.major}
      />

      <ScrollView contentContainerStyle={styles.content}>
        <Text style={styles.sectionTitle}>Thống kê khóa học</Text>
        <View style={styles.statsRow}>
          {stats.map((item) => (
            <StatCard
              key={item.id}
              label={item.label}
              value={item.value}
              accentColor={item.accentColor}
            />
          ))}
        </View>

        <Text style={styles.sectionTitle}>Danh sách môn học</Text>
        {courses.map((course) => (
          <CourseCard
            key={course.id}
            title={course.title}
            instructor={course.instructor}
            progress={course.progress}
            status={course.status}
          />
        ))}
      </ScrollView>

      <BottomMenu activeTab={activeTab} onSelectTab={setActiveTab} />
    </View>
  );
}

const styles = StyleSheet.create({
  screen: {
    flex: 1,
    backgroundColor: '#f8fafc',
  },
  content: {
    padding: 16,
    paddingBottom: 24,
  },
  sectionTitle: {
    fontSize: 17,
    fontWeight: 'bold',
    color: '#0f172a',
    marginBottom: 10,
    marginTop: 6,
  },
  statsRow: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    gap: 10,
    marginBottom: 14,
  },
});
```

Header.js
```
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

export default function Header({ greeting, name, studentId, major }) {
  return (
    <View style={styles.header}>
      <Text style={styles.greeting}>{greeting}</Text>
      <Text style={styles.name}>{name}</Text>
      <Text style={styles.meta}>MSSV: {studentId} • Ngành: {major}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  header: {
    paddingTop: 48,
    paddingBottom: 18,
    paddingHorizontal: 16,
    backgroundColor: '#1d4ed8',
  },
  greeting: {
    color: '#dbeafe',
    fontSize: 13,
  },
  name: {
    color: '#ffffff',
    fontSize: 21,
    fontWeight: 'bold',
    marginTop: 4,
  },
  meta: {
    color: '#e0e7ff',
    fontSize: 13,
    marginTop: 4,
  },
});
```

StatCard.js
```
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

export default function StatCard({ label, value, accentColor = '#2563eb' }) {
  return (
    <View style={[styles.card, { borderTopColor: accentColor }]}>
      <Text style={[styles.value, { color: accentColor }]}>{value}</Text>
      <Text style={styles.label}>{label}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    flex: 1,
    backgroundColor: '#ffffff',
    borderRadius: 10,
    paddingVertical: 14,
    paddingHorizontal: 10,
    borderTopWidth: 4,
    borderWidth: 1,
    borderColor: '#e2e8f0',
    alignItems: 'center',
  },
  value: {
    fontSize: 18,
    fontWeight: 'bold',
  },
  label: {
    fontSize: 12,
    color: '#475569',
    marginTop: 4,
    textAlign: 'center',
  },
});
```

CourseCard.js
```
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

export default function CourseCard({ title, instructor, progress, status }) {
  return (
    <View style={styles.card}>
      <View style={styles.topRow}>
        <Text style={styles.title}>{title}</Text>
        <Text style={styles.badge}>{status}</Text>
      </View>
      <Text style={styles.instructor}>Giảng viên: {instructor}</Text>
      <Text style={styles.progress}>Tiến độ hoàn thành: {progress}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: '#ffffff',
    borderRadius: 10,
    padding: 14,
    marginBottom: 10,
    borderWidth: 1,
    borderColor: '#e2e8f0',
  },
  topRow: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    gap: 8,
  },
  title: {
    flex: 1,
    fontSize: 16,
    fontWeight: 'bold',
    color: '#0f172a',
  },
  badge: {
    fontSize: 12,
    fontWeight: '600',
    color: '#1d4ed8',
    backgroundColor: '#eff6ff',
    paddingHorizontal: 8,
    paddingVertical: 4,
    borderRadius: 6,
  },
  instructor: {
    fontSize: 13,
    color: '#475569',
    marginTop: 6,
  },
  progress: {
    fontSize: 13,
    color: '#0f766e',
    fontWeight: '600',
    marginTop: 4,
  },
});
```

BottomMenu.js
```
import React from 'react';
import { View, TouchableOpacity, Text, StyleSheet } from 'react-native';

const TABS = [
  { key: 'Home', label: 'Trang chủ' },
  { key: 'Courses', label: 'Môn học' },
  { key: 'Profile', label: 'Cá nhân' },
];

export default function BottomMenu({ activeTab, onSelectTab }) {
  return (
    <View style={styles.menu}>
      {TABS.map((tab) => {
        const isActive = activeTab === tab.key;
        return (
          <TouchableOpacity
            key={tab.key}
            style={styles.tabBtn}
            onPress={() => onSelectTab(tab.key)}
          >
            <Text style={[styles.tabText, isActive && styles.activeText]}>
              {tab.label}
            </Text>
          </TouchableOpacity>
        );
      })}
    </View>
  );
}

const styles = StyleSheet.create({
  menu: {
    flexDirection: 'row',
    backgroundColor: '#ffffff',
    borderTopWidth: 1,
    borderColor: '#cbd5e1',
    paddingVertical: 10,
    paddingBottom: 16,
  },
  tabBtn: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    paddingVertical: 4,
  },
  tabText: {
    fontSize: 14,
    color: '#64748b',
    fontWeight: '500',
  },
  activeText: {
    color: '#1d4ed8',
    fontWeight: 'bold',
  },
});
```

Kết quả hiển thị

<img width="422" height="748" alt="image" src="https://github.com/user-attachments/assets/73e530b2-392e-48bb-8815-dda7fe680a63" />
