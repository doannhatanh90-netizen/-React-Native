link bai tap

https://snack.expo.dev/@doanmainhatanh/scheduleapp

App.js là tập tin chính của ứng dụng ScheduleApp, chịu trách nhiệm xây dựng giao diện, quản lý dữ liệu lịch học và điều phối hoạt động của toàn bộ ứng dụng.
- Khởi tạo dữ liệu lịch học và 7 ngày trong tuần.
- Hiển thị tên ứng dụng và thông tin sinh viên.
- Sử dụng useState để quản lý trạng thái ngày được chọn.
- Xử lý sự kiện khi người dùng nhấn chọn ngày.
- Lọc và cập nhật danh sách môn học tương ứng.
- Hiển thị thông tin môn học, phòng học, giờ học và giảng viên.
- Hiển thị thông báo khi không có lịch học.
- Kết nối và quản lý các component trong ứng dụng.
- Sử dụng StyleSheet để thiết kế màu sắc, bố cục và định dạng giao diện.

```

import React, { useState } from 'react';
import {
  View,
  Text,
  StyleSheet,
  TouchableOpacity,
  ScrollView,
  SafeAreaView,
  StatusBar,
} from 'react-native';

const STUDENT_NAME = 'Đoàn Mai Nhật Anh';

const DAYS = [
  { id: 0, name: 'T2', date: 21 },
  { id: 1, name: 'T3', date: 22 },
  { id: 2, name: 'T4', date: 23 },
  { id: 3, name: 'T5', date: 24 },
  { id: 4, name: 'T6', date: 25 },
  { id: 5, name: 'T7', date: 26 },
  { id: 6, name: 'CN', date: 27 },
];

const SCHEDULES = [
  {
    id: 1,
    day: 0,
    subject: 'Lập trình NodeJS',
    room: 'A201',
    time: '07:00 - 09:30',
    teacher: 'Nguyễn Văn Minh',
    color: '#6366F1',
    background: '#EEF2FF',
    icon: '💻',
  },
  {
    id: 2,
    day: 0,
    subject: 'React Native',
    room: 'B302',
    time: '09:45 - 11:30',
    teacher: 'Trần Thanh Hùng',
    color: '#0891B2',
    background: '#ECFEFF',
    icon: '📱',
  },
  {
    id: 3,
    day: 0,
    subject: 'Cơ sở dữ liệu',
    room: 'A105',
    time: '13:00 - 15:30',
    teacher: 'Lê Thị Hương',
    color: '#D97706',
    background: '#FFFBEB',
    icon: '🗄️',
  },
  {
    id: 4,
    day: 1,
    subject: 'Thiết kế Web',
    room: 'B201',
    time: '07:00 - 09:30',
    teacher: 'Phạm Quốc Anh',
    color: '#DB2777',
    background: '#FDF2F8',
    icon: '🎨',
  },
  {
    id: 5,
    day: 2,
    subject: 'Mạng máy tính',
    room: 'C102',
    time: '09:00 - 11:30',
    teacher: 'Nguyễn Hoàng Nam',
    color: '#059669',
    background: '#ECFDF5',
    icon: '🌐',
  },
  {
    id: 6,
    day: 3,
    subject: 'React Native',
    room: 'B302',
    time: '13:00 - 15:30',
    teacher: 'Trần Thanh Hùng',
    color: '#0891B2',
    background: '#ECFEFF',
    icon: '📱',
  },
  {
    id: 7,
    day: 4,
    subject: 'Tiếng Anh chuyên ngành',
    room: 'A203',
    time: '07:00 - 09:30',
    teacher: 'Lê Thanh Mai',
    color: '#7C3AED',
    background: '#F5F3FF',
    icon: '📚',
  },
];

// Component Header
function Header() {
  return (
    <View style={styles.header}>
      <View style={styles.headerTop}>
        <Text style={styles.brand}>SCHEDULE APP</Text>
        <Text style={styles.headerIcon}>📅</Text>
      </View>

      <Text style={styles.headerTitle}>
        Lịch học của tôi
      </Text>

      <Text style={styles.studentName}>
        Xin chào, {STUDENT_NAME}
      </Text>

      <Text style={styles.headerDescription}>
        Quản lý thời gian học tập hiệu quả
      </Text>
    </View>
  );
}

// Component chọn ngày
function DaySelector({ selectedDay, onSelectDay }) {
  return (
    <View style={styles.calendar}>
      <View style={styles.sectionRow}>
        <Text style={styles.monthTitle}>
          Tháng 12, 2026
        </Text>
        <Text style={styles.calendarIcon}>🗓️</Text>
      </View>

      <View style={styles.daysRow}>
        {DAYS.map((day) => {
          const active = selectedDay === day.id;

          return (
            <TouchableOpacity
              key={day.id}
              activeOpacity={0.75}
              onPress={() => onSelectDay(day.id)}
              style={[
                styles.dayButton,
                active && styles.activeDay,
              ]}
            >
              <Text
                style={[
                  styles.dayName,
                  active && styles.activeText,
                ]}
              >
                {day.name}
              </Text>

              <Text
                style={[
                  styles.dayDate,
                  active && styles.activeText,
                ]}
              >
                {day.date}
              </Text>

              <View
                style={[
                  styles.dayDot,
                  active && styles.activeDot,
                ]}
              />
            </TouchableOpacity>
          );
        })}
      </View>
    </View>
  );
}

// Component thẻ môn học
function ScheduleCard({ item }) {
  return (
    <View
      style={[
        styles.scheduleCard,
        { borderLeftColor: item.color },
      ]}
    >
      <View style={styles.cardHeading}>
        <View
          style={[
            styles.subjectIcon,
            { backgroundColor: item.background },
          ]}
        >
          <Text style={styles.emoji}>
            {item.icon}
          </Text>
        </View>

        <View style={styles.subjectContent}>
          <Text
            style={[
              styles.subjectName,
              { color: item.color },
            ]}
          >
            {item.subject}
          </Text>

          <Text style={styles.subjectLabel}>
            Lịch học chính khóa
          </Text>
        </View>
      </View>

      <View style={styles.cardDivider} />

      <Text style={styles.infoText}>
        🕒  Giờ học: {item.time}
      </Text>

      <Text style={styles.infoText}>
        📍  Phòng học: {item.room}
      </Text>

      <Text style={styles.infoText}>
        👨‍🏫  GV: {item.teacher}
      </Text>
    </View>
  );
}

// Component thông báo không có lịch
function EmptySchedule() {
  return (
    <View style={styles.emptyBox}>
      <Text style={styles.emptyIcon}>🌤️</Text>

      <Text style={styles.emptyTitle}>
        Không có lịch học
      </Text>

      <Text style={styles.emptyDescription}>
        Hôm nay bạn được nghỉ.
        Hãy dành thời gian thư giãn và ôn tập nhé!
      </Text>
    </View>
  );
}

// Component thống kê
function Summary({ count }) {
  return (
    <View style={styles.summary}>
      <View style={styles.summaryItem}>
        <Text style={styles.summaryNumber}>
          {SCHEDULES.length}
        </Text>
        <Text style={styles.summaryLabel}>
          Buổi học trong tuần
        </Text>
      </View>

      <View style={styles.summaryLine} />

      <View style={styles.summaryItem}>
        <Text style={styles.summaryNumber}>
          {count}
        </Text>
        <Text style={styles.summaryLabel}>
          Buổi học trong ngày
        </Text>
      </View>
    </View>
  );
}

// Component chính
export default function App() {
  const [selectedDay, setSelectedDay] = useState(0);

  const filteredSchedules = SCHEDULES.filter(
    (item) => item.day === selectedDay
  );

  return (
    <SafeAreaView style={styles.safeArea}>
      <StatusBar
        barStyle="dark-content"
        backgroundColor="#EEF2FF"
      />

      <ScrollView
        showsVerticalScrollIndicator={false}
        contentContainerStyle={styles.container}
      >
        <Header />

        <Summary count={filteredSchedules.length} />

        <DaySelector
          selectedDay={selectedDay}
          onSelectDay={setSelectedDay}
        />

        <View style={styles.sectionRow}>
          <Text style={styles.sectionTitle}>
            Lịch học trong ngày
          </Text>

          <View style={styles.countBadge}>
            <Text style={styles.countText}>
              {filteredSchedules.length} buổi
            </Text>
          </View>
        </View>

        <Text style={styles.selectedDate}>
          {DAYS[selectedDay].name === 'CN'
            ? 'Chủ nhật'
            : `Thứ ${selectedDay + 2}`}
          , ngày {DAYS[selectedDay].date}/12/2026
        </Text>

        {filteredSchedules.length > 0 ? (
          filteredSchedules.map((item) => (
            <ScheduleCard
              key={item.id}
              item={item}
            />
          ))
        ) : (
          <EmptySchedule />
        )}

        <View style={styles.footer}>
          <Text style={styles.footerTitle}>
            SCHEDULE APP
          </Text>

          <Text style={styles.footerText}>
            Phát triển bởi {STUDENT_NAME}
          </Text>

          <Text style={styles.footerText}>
            React Native • Bài 02 - Bt06
          </Text>
        </View>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  safeArea: {
    flex: 1,
    backgroundColor: '#EEF2FF',
  },

  container: {
    padding: 16,
    paddingTop: 24,
    paddingBottom: 30,
  },

  header: {
    backgroundColor: '#312E81',
    borderRadius: 24,
    padding: 22,
    marginBottom: 16,
  },

  headerTop: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    marginBottom: 18,
  },

  brand: {
    color: '#C7D2FE',
    fontSize: 13,
    fontWeight: '800',
    letterSpacing: 2,
  },

  headerIcon: {
    fontSize: 28,
  },

  headerTitle: {
    fontSize: 30,
    fontWeight: '900',
    color: '#FFFFFF',
    marginBottom: 10,
  },

  studentName: {
    color: '#E0E7FF',
    fontSize: 16,
    fontWeight: '600',
  },

  headerDescription: {
    color: '#C7D2FE',
    fontSize: 12,
    marginTop: 8,
  },

  summary: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: '#FFFFFF',
    borderRadius: 20,
    paddingVertical: 20,
    marginBottom: 22,
  },

  summaryItem: {
    flex: 1,
    alignItems: 'center',
  },

  summaryNumber: {
    fontSize: 30,
    fontWeight: '900',
    color: '#4F46E5',
  },

  summaryLabel: {
    color: '#64748B',
    fontSize: 11,
    marginTop: 5,
    textAlign: 'center',
  },

  summaryLine: {
    width: 1,
    height: 40,
    backgroundColor: '#E2E8F0',
  },

  calendar: {
    marginBottom: 25,
  },

  sectionRow: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    marginBottom: 14,
  },

  monthTitle: {
    fontSize: 20,
    fontWeight: '800',
    color: '#1E293B',
  },

  calendarIcon: {
    fontSize: 23,
  },

  daysRow: {
    flexDirection: 'row',
    justifyContent: 'space-between',
  },

  dayButton: {
    flex: 1,
    marginHorizontal: 2,
    backgroundColor: '#FFFFFF',
    paddingVertical: 14,
    alignItems: 'center',
    borderRadius: 15,
  },

  activeDay: {
    backgroundColor: '#4F46E5',
    elevation: 5,
    shadowColor: '#4F46E5',
    shadowOffset: { width: 0, height: 4 },
    shadowOpacity: 0.3,
    shadowRadius: 5,
  },

  dayName: {
    fontSize: 12,
    fontWeight: '600',
    color: '#64748B',
  },

  dayDate: {
    fontSize: 20,
    fontWeight: '800',
    color: '#1E293B',
    marginVertical: 7,
  },

  activeText: {
    color: '#FFFFFF',
  },

  dayDot: {
    width: 5,
    height: 5,
    borderRadius: 3,
    backgroundColor: '#CBD5E1',
  },

  activeDot: {
    backgroundColor: '#FFFFFF',
  },

  sectionTitle: {
    fontSize: 20,
    fontWeight: '800',
    color: '#1E293B',
  },

  countBadge: {
    backgroundColor: '#DDD6FE',
    borderRadius: 12,
    paddingHorizontal: 12,
    paddingVertical: 7,
  },

  countText: {
    color: '#5B21B6',
    fontWeight: '700',
    fontSize: 12,
  },

  selectedDate: {
    color: '#64748B',
    fontSize: 14,
    marginBottom: 15,
  },

  scheduleCard: {
    backgroundColor: '#FFFFFF',
    borderRadius: 18,
    borderLeftWidth: 5,
    padding: 17,
    marginBottom: 14,
    elevation: 2,
    shadowColor: '#64748B',
    shadowOffset: { width: 0, height: 3 },
    shadowOpacity: 0.08,
    shadowRadius: 8,
  },

  cardHeading: {
    flexDirection: 'row',
    alignItems: 'center',
  },

  subjectIcon: {
    width: 48,
    height: 48,
    borderRadius: 14,
    justifyContent: 'center',
    alignItems: 'center',
    marginRight: 12,
  },

  emoji: {
    fontSize: 24,
  },

  subjectContent: {
    flex: 1,
  },

  subjectName: {
    fontSize: 18,
    fontWeight: '800',
  },

  subjectLabel: {
    fontSize: 11,
    color: '#94A3B8',
    marginTop: 4,
  },

  cardDivider: {
    height: 1,
    backgroundColor: '#F1F5F9',
    marginVertical: 13,
  },

  infoText: {
    color: '#475569',
    fontSize: 14,
    marginBottom: 9,
    lineHeight: 21,
  },

  emptyBox: {
    backgroundColor: '#FFFFFF',
    padding: 35,
    borderRadius: 24,
    alignItems: 'center',
  },

  emptyIcon: {
    fontSize: 65,
    marginBottom: 15,
  },

  emptyTitle: {
    fontSize: 22,
    fontWeight: '800',
    color: '#312E81',
  },

  emptyDescription: {
    textAlign: 'center',
    color: '#64748B',
    fontSize: 14,
    lineHeight: 23,
    marginTop: 12,
  },

  footer: {
    alignItems: 'center',
    marginTop: 22,
    paddingVertical: 15,
  },

  footerTitle: {
    fontWeight: '900',
    color: '#4F46E5',
    letterSpacing: 2,
    fontSize: 13,
    marginBottom: 8,
  },

  footerText: {
    fontSize: 12,
    color: '#64748B',
    marginTop: 4,
  },
});
```

1. Header

Hiển thị tên ứng dụng, họ tên sinh viên và lời chào, tạo điểm nhấn cho giao diện.

```
function Header() {
  return (
    <View style={styles.header}>
      <View style={styles.headerTop}>
        <Text style={styles.brand}>SCHEDULE APP</Text>
        <Text style={styles.headerIcon}>📅</Text>
      </View>

      <Text style={styles.headerTitle}>
        Lịch học của tôi
      </Text>

      <Text style={styles.studentName}>
        Xin chào, {STUDENT_NAME}
      </Text>

      <Text style={styles.headerDescription}>
        Quản lý thời gian học tập hiệu quả
      </Text>
    </View>
  );
}
```

DaySelector

Hiển thị 7 ngày trong tuần theo hàng ngang, cho phép người dùng lựa chọn ngày và thay đổi màu sắc của ngày đang được chọn.

```
function DaySelector({ selectedDay, onSelectDay }) {
  return (
    <View style={styles.calendar}>
      <View style={styles.sectionRow}>
        <Text style={styles.monthTitle}>
          Tháng 12, 2026
        </Text>
        <Text style={styles.calendarIcon}>🗓️</Text>
      </View>

      <View style={styles.daysRow}>
        {DAYS.map((day) => {
          const active = selectedDay === day.id;

          return (
            <TouchableOpacity
              key={day.id}
              activeOpacity={0.75}
              onPress={() => onSelectDay(day.id)}
              style={[
                styles.dayButton,
                active && styles.activeDay,
              ]}
            >
              <Text style={[
                styles.dayName,
                active && styles.activeText,
              ]}>
                {day.name}
              </Text>

              <Text style={[
                styles.dayDate,
                active && styles.activeText,
              ]}>
                {day.date}
              </Text>

              <View style={[
                styles.dayDot,
                active && styles.activeDot,
              ]} />
            </TouchableOpacity>
          );
        })}
      </View>
    </View>
  );
}
```

ScheduleCard

Hiển thị thông tin môn học gồm tên môn, phòng học, giờ học và giảng viên. Sử dụng màu sắc riêng để phân biệt các môn học.

```
function ScheduleCard({ item }) {
  return (
    <View style={[
      styles.scheduleCard,
      { borderLeftColor: item.color },
    ]}>
      <View style={styles.cardHeading}>
        <View style={[
          styles.subjectIcon,
          { backgroundColor: item.background },
        ]}>
          <Text style={styles.emoji}>
            {item.icon}
          </Text>
        </View>

        <View style={styles.subjectContent}>
          <Text style={[
            styles.subjectName,
            { color: item.color },
          ]}>
            {item.subject}
          </Text>

          <Text style={styles.subjectLabel}>
            Lịch học chính khóa
          </Text>
        </View>
      </View>

      <View style={styles.cardDivider} />

      <Text style={styles.infoText}>
        🕒 Giờ học: {item.time}
      </Text>

      <Text style={styles.infoText}>
        📍 Phòng học: {item.room}
      </Text>

      <Text style={styles.infoText}>
        👨‍🏫 GV: {item.teacher}
      </Text>
    </View>
  );
}
```

EmptySchedule

Hiển thị thông báo khi ngày được chọn không có lịch học.

```
function EmptySchedule() {
  return (
    <View style={styles.emptyBox}>
      <Text style={styles.emptyIcon}>🌤️</Text>

      <Text style={styles.emptyTitle}>
        Không có lịch học
      </Text>

      <Text style={styles.emptyDescription}>
        Hôm nay bạn được nghỉ.
        Hãy dành thời gian thư giãn và ôn tập nhé!
      </Text>
    </View>
  );
}
```
Summary

Thống kê tổng số buổi học trong tuần và số buổi học trong ngày được chọn.

```
function Summary({ count }) {
  return (
    <View style={styles.summary}>
      <View style={styles.summaryItem}>
        <Text style={styles.summaryNumber}>
          {SCHEDULES.length}
        </Text>

        <Text style={styles.summaryLabel}>
          Buổi học trong tuần
        </Text>
      </View>

      <View style={styles.summaryLine} />

      <View style={styles.summaryItem}>
        <Text style={styles.summaryNumber}>
          {count}
        </Text>

        <Text style={styles.summaryLabel}>
          Buổi học trong ngày
        </Text>
      </View>
    </View>
  );
}
```

ket qua

<img width="420" height="756" alt="image" src="https://github.com/user-attachments/assets/201c39a6-d26d-47de-8f12-bd32465e8d68" />

<img width="420" height="756" alt="image" src="https://github.com/user-attachments/assets/3cf83094-6689-4271-ba59-b3d621168a13" />
