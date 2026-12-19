link bai tap

https://snack.expo.dev/@doanmainhatanh/flashcardapp

1. App.js

Là tập tin chính, điều khiển toàn bộ hoạt động của ứng dụng.

Quản lý dữ liệu 30 từ vựng thuộc 3 chủ đề.

Sử dụng useState để quản lý trạng thái học tập.

Điều khiển chuyển đổi giữa màn hình chọn bộ từ, học từ vựng và kết quả.

Xử lý chức năng chuyển thẻ, đánh dấu đã nhớ và cần ôn tập.

Kết nối và truyền dữ liệu cho các component thông qua props.

```
import React, { useState } from 'react';
import {
  View,
  Text,
  StyleSheet,
  SafeAreaView,
  ScrollView,
  StatusBar,
  TouchableOpacity,
  Platform,
} from 'react-native';

import DeckCard from './components/DeckCard';
import Flashcard from './components/Flashcard';
import ProgressBar from './components/ProgressBar';
import StudyControls from './components/StudyControls';
import ResultSummary from './components/ResultSummary';

const decks = [
  {
    id: 1,
    title: 'Thế giới động vật',
    icon: '🐯',
    color: '#7C3AED',
    words: [
      { en: 'Tiger', vi: 'Con hổ', icon: '🐯' },
      { en: 'Lion', vi: 'Sư tử', icon: '🦁' },
      { en: 'Elephant', vi: 'Con voi', icon: '🐘' },
      { en: 'Monkey', vi: 'Con khỉ', icon: '🐒' },
      { en: 'Rabbit', vi: 'Con thỏ', icon: '🐰' },
      { en: 'Dog', vi: 'Con chó', icon: '🐶' },
      { en: 'Cat', vi: 'Con mèo', icon: '🐱' },
      { en: 'Panda', vi: 'Gấu trúc', icon: '🐼' },
      { en: 'Bear', vi: 'Con gấu', icon: '🐻' },
      { en: 'Fox', vi: 'Con cáo', icon: '🦊' },
    ],
  },
  {
    id: 2,
    title: 'Trái cây nhiệt đới',
    icon: '🍓',
    color: '#DB2777',
    words: [
      { en: 'Apple', vi: 'Quả táo', icon: '🍎' },
      { en: 'Banana', vi: 'Quả chuối', icon: '🍌' },
      { en: 'Orange', vi: 'Quả cam', icon: '🍊' },
      { en: 'Mango', vi: 'Quả xoài', icon: '🥭' },
      { en: 'Grapes', vi: 'Quả nho', icon: '🍇' },
      { en: 'Pineapple', vi: 'Quả dứa', icon: '🍍' },
      { en: 'Watermelon', vi: 'Dưa hấu', icon: '🍉' },
      { en: 'Strawberry', vi: 'Dâu tây', icon: '🍓' },
      { en: 'Peach', vi: 'Quả đào', icon: '🍑' },
      { en: 'Coconut', vi: 'Quả dừa', icon: '🥥' },
    ],
  },
  {
    id: 3,
    title: 'Công nghệ thông tin',
    icon: '💻',
    color: '#2563EB',
    words: [
      { en: 'Computer', vi: 'Máy tính', icon: '💻' },
      { en: 'Keyboard', vi: 'Bàn phím', icon: '⌨️' },
      { en: 'Mouse', vi: 'Chuột máy tính', icon: '🖱️' },
      { en: 'Monitor', vi: 'Màn hình', icon: '🖥️' },
      { en: 'Phone', vi: 'Điện thoại', icon: '📱' },
      { en: 'Camera', vi: 'Máy ảnh', icon: '📷' },
      { en: 'Robot', vi: 'Người máy', icon: '🤖' },
      { en: 'Printer', vi: 'Máy in', icon: '🖨️' },
      { en: 'Battery', vi: 'Pin', icon: '🔋' },
      { en: 'Internet', vi: 'Mạng Internet', icon: '🌐' },
    ],
  },
];

export default function App() {
  const [screen, setScreen] = useState('home');
  const [selectedDeck, setSelectedDeck] = useState(null);
  const [currentIndex, setCurrentIndex] = useState(0);
  const [answers, setAnswers] = useState({});

  const startStudy = (deck) => {
    setSelectedDeck(deck);
    setCurrentIndex(0);
    setAnswers({});
    setScreen('study');
  };

  const goHome = () => {
    setScreen('home');
    setSelectedDeck(null);
    setCurrentIndex(0);
    setAnswers({});
  };

  const markWord = (status) => {
    setAnswers((previous) => ({
      ...previous,
      [currentIndex]: status,
    }));
  };

  const nextCard = () => {
    if (!selectedDeck) return;

    if (currentIndex < selectedDeck.words.length - 1) {
      setCurrentIndex((previous) => previous + 1);
    } else {
      setScreen('result');
    }
  };

  const previousCard = () => {
    if (currentIndex > 0) {
      setCurrentIndex((previous) => previous - 1);
    }
  };

  const remembered = Object.values(answers).filter(
    (value) => value === 'remember'
  ).length;

  const total = selectedDeck
    ? selectedDeck.words.length
    : 0;

  const review = total - remembered;

  return (
    <SafeAreaView style={styles.safeArea}>
      <StatusBar
        barStyle="light-content"
        backgroundColor="#312E81"
      />

      <View style={styles.header}>
        <Text style={styles.brand}>✦ FLASHCARD APP</Text>
        <Text style={styles.headerSubtitle}>
          Học mỗi ngày – Tiến bộ mỗi ngày
        </Text>
      </View>

      <ScrollView
        style={styles.body}
        contentContainerStyle={styles.content}
        showsVerticalScrollIndicator={false}
      >
        {screen === 'home' && (
          <View>
            <View style={styles.banner}>
              <Text style={styles.bannerIcon}>📚</Text>
              <Text style={styles.bannerTitle}>
                Khám phá từ vựng
              </Text>
              <Text style={styles.bannerText}>
                Chạm, lật thẻ và ghi nhớ tiếng Anh
                theo cách thú vị hơn.
              </Text>

              <View style={styles.statsRow}>
                <View style={styles.stat}>
                  <Text style={styles.statNumber}>3</Text>
                  <Text style={styles.statLabel}>
                    Chủ đề
                  </Text>
                </View>

                <View style={styles.stat}>
                  <Text style={styles.statNumber}>30</Text>
                  <Text style={styles.statLabel}>
                    Từ vựng
                  </Text>
                </View>

                <View style={styles.stat}>
                  <Text style={styles.statNumber}>100%</Text>
                  <Text style={styles.statLabel}>
                    Miễn phí
                  </Text>
                </View>
              </View>
            </View>

            <Text style={styles.sectionTitle}>
              Chọn bộ từ vựng
            </Text>

            <Text style={styles.description}>
              Hãy chọn chủ đề bạn muốn học hôm nay.
            </Text>

            {decks.map((deck) => (
              <DeckCard
                key={deck.id}
                deck={deck}
                onPress={() => startStudy(deck)}
              />
            ))}
          </View>
        )}

        {screen === 'study' && selectedDeck && (
          <View>
            <TouchableOpacity
              style={styles.backButton}
              onPress={goHome}
            >
              <Text style={styles.backText}>
                ← Danh sách bộ từ
              </Text>
            </TouchableOpacity>

            <Text style={styles.studyTitle}>
              {selectedDeck.icon} {selectedDeck.title}
            </Text>

            <ProgressBar
              current={currentIndex + 1}
              total={selectedDeck.words.length}
            />

            <Flashcard
              key={`${selectedDeck.id}-${currentIndex}`}
              word={selectedDeck.words[currentIndex]}
            />

            <View style={styles.statusBox}>
              <Text style={styles.statusText}>
                {answers[currentIndex] === 'remember'
                  ? '✓ Bạn đã ghi nhớ từ này'
                  : answers[currentIndex] === 'review'
                  ? '↻ Từ này cần được ôn tập'
                  : 'Hãy lật thẻ và đánh giá khả năng ghi nhớ'}
              </Text>
            </View>

            <StudyControls
              onPrevious={previousCard}
              onNext={nextCard}
              onRemember={() => markWord('remember')}
              onReview={() => markWord('review')}
              isFirst={currentIndex === 0}
              isLast={
                currentIndex === selectedDeck.words.length - 1
              }
              status={answers[currentIndex]}
            />

            <View style={styles.studyStats}>
              <Text style={styles.rememberText}>
                ✓ Đã nhớ: {remembered}
              </Text>

              <Text style={styles.reviewText}>
                ↻ Cần ôn: {
                  Object.values(answers).filter(
                    (value) => value === 'review'
                  ).length
                }
              </Text>
            </View>
          </View>
        )}

        {screen === 'result' && selectedDeck && (
          <ResultSummary
            remembered={remembered}
            review={review}
            total={total}
            onRestart={() => startStudy(selectedDeck)}
            onHome={goHome}
          />
        )}

        <View style={styles.footer}>
          <Text style={styles.footerText}>
            Đoàn Mai Nhật Anh
          </Text>
          <Text style={styles.footerSmall}>
            React Native • Bài 02 – Bt09
          </Text>
        </View>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  safeArea: {
    flex: 1,
    backgroundColor: '#312E81',
    paddingTop:
      Platform.OS === 'android'
        ? StatusBar.currentHeight || 0
        : 0,
  },
  header: {
    backgroundColor: '#312E81',
    paddingHorizontal: 22,
    paddingVertical: 24,
  },
  brand: {
    color: '#FFFFFF',
    fontSize: 25,
    fontWeight: '900',
    letterSpacing: 1,
  },
  headerSubtitle: {
    color: '#C7D2FE',
    fontSize: 13,
    marginTop: 8,
  },
  body: {
    flex: 1,
    backgroundColor: '#F5F3FF',
    borderTopLeftRadius: 28,
    borderTopRightRadius: 28,
  },
  content: {
    padding: 20,
    paddingBottom: 35,
  },
  banner: {
    backgroundColor: '#E0E7FF',
    borderRadius: 26,
    padding: 22,
    alignItems: 'center',
  },
  bannerIcon: {
    fontSize: 60,
  },
  bannerTitle: {
    fontSize: 27,
    fontWeight: '900',
    color: '#312E81',
    marginTop: 10,
    textAlign: 'center',
  },
  bannerText: {
    color: '#475569',
    fontSize: 15,
    lineHeight: 23,
    textAlign: 'center',
    marginTop: 12,
  },
  statsRow: {
    flexDirection: 'row',
    justifyContent: 'space-around',
    width: '100%',
    marginTop: 22,
  },
  stat: {
    alignItems: 'center',
    flex: 1,
  },
  statNumber: {
    color: '#4338CA',
    fontSize: 24,
    fontWeight: 'bold',
  },
  statLabel: {
    color: '#64748B',
    fontSize: 13,
    marginTop: 5,
  },
  sectionTitle: {
    fontSize: 24,
    color: '#1E1B4B',
    fontWeight: 'bold',
    marginTop: 28,
  },
  description: {
    color: '#64748B',
    fontSize: 14,
    marginTop: 8,
    marginBottom: 20,
  },
  backButton: {
    alignSelf: 'flex-start',
    backgroundColor: '#E0E7FF',
    padding: 12,
    borderRadius: 12,
    marginBottom: 20,
  },
  backText: {
    color: '#4338CA',
    fontWeight: 'bold',
  },
  studyTitle: {
    fontSize: 25,
    fontWeight: 'bold',
    color: '#312E81',
  },
  statusBox: {
    backgroundColor: '#E0E7FF',
    padding: 14,
    borderRadius: 12,
    marginBottom: 18,
  },
  statusText: {
    color: '#4338CA',
    textAlign: 'center',
    fontSize: 14,
    fontWeight: '600',
  },
  studyStats: {
    flexDirection: 'row',
    justifyContent: 'space-around',
    backgroundColor: '#FFFFFF',
    borderRadius: 15,
    padding: 18,
    marginTop: 10,
  },
  rememberText: {
    color: '#059669',
    fontWeight: 'bold',
  },
  reviewText: {
    color: '#EA580C',
    fontWeight: 'bold',
  },
  footer: {
    marginTop: 35,
    alignItems: 'center',
  },
  footerText: {
    color: '#4338CA',
    fontSize: 15,
    fontWeight: 'bold',
  },
  footerSmall: {
    color: '#94A3B8',
    fontSize: 12,
    marginTop: 6,
  },
});
```

2. DeckCard.js

Hiển thị danh sách các bộ từ vựng.

Hiển thị tên chủ đề, biểu tượng và số lượng từ.

Sử dụng TouchableOpacity để xử lý sự kiện chọn bộ từ.

Giúp người dùng lựa chọn chủ đề muốn học.

```
import React from 'react';
import {
  View, Text, StyleSheet, TouchableOpacity
} from 'react-native';

export default function DeckCard({ deck, onPress }) {
  return (
    <TouchableOpacity
      style={[styles.card, { backgroundColor: deck.color }]}
      onPress={onPress}
      activeOpacity={0.8}
    >
      <Text style={styles.icon}>{deck.icon}</Text>

      <View style={styles.content}>
        <Text style={styles.title}>{deck.title}</Text>
        <Text style={styles.subtitle}>
          {deck.words.length} từ vựng
        </Text>
      </View>

      <Text style={styles.arrow}>›</Text>
    </TouchableOpacity>
  );
}

const styles = StyleSheet.create({
  card: {
    flexDirection: 'row',
    alignItems: 'center',
    padding: 22,
    borderRadius: 22,
    marginBottom: 16,
    elevation: 4,
  },
  icon: {
    fontSize: 42,
    marginRight: 18,
  },
  content: {
    flex: 1,
  },
  title: {
    fontSize: 22,
    fontWeight: 'bold',
    color: '#FFFFFF',
  },
  subtitle: {
    color: '#FFFFFF',
    fontSize: 15,
    marginTop: 6,
  },
  arrow: {
    color: '#FFFFFF',
    fontSize: 38,
  },
});
```

3. Flashcard.js

Hiển thị từ tiếng Anh ở mặt trước và nghĩa tiếng Việt ở mặt sau.

Sử dụng Animated.Value để quản lý giá trị chuyển động.

Sử dụng Animated.timing để tạo hiệu ứng lật thẻ.

Sử dụng interpolate và rotateY để tạo hiệu ứng xoay 3D.

Tự động đưa thẻ về mặt trước khi chuyển sang từ mới.

```
import React, { useRef, useState, useEffect } from 'react';
import {
  View, Text, StyleSheet,
  Animated, TouchableOpacity
} from 'react-native';

export default function Flashcard({ word }) {
  const rotation = useRef(new Animated.Value(0)).current;
  const [flipped, setFlipped] = useState(false);

  useEffect(() => {
    rotation.stopAnimation();
    rotation.setValue(0);
    setFlipped(false);
  }, [word, rotation]);

  const flipCard = () => {
    Animated.timing(rotation, {
      toValue: flipped ? 0 : 1,
      duration: 450,
      useNativeDriver: true,
    }).start();

    setFlipped(!flipped);
  };

  const frontRotation = rotation.interpolate({
    inputRange: [0, 1],
    outputRange: ['0deg', '180deg'],
  });

  const backRotation = rotation.interpolate({
    inputRange: [0, 1],
    outputRange: ['180deg', '360deg'],
  });

  return (
    <TouchableOpacity
      activeOpacity={1}
      onPress={flipCard}
    >
      <View style={styles.container}>
        <Animated.View
          style={[
            styles.card,
            styles.front,
            {
              transform: [
                { perspective: 1000 },
                { rotateY: frontRotation },
              ],
            },
          ]}
        >
          <Text style={styles.label}>TIẾNG ANH</Text>
          <Text style={styles.icon}>{word.icon}</Text>
          <Text style={styles.word}>{word.en}</Text>
          <Text style={styles.hint}>Chạm để xem nghĩa</Text>
        </Animated.View>

        <Animated.View
          style={[
            styles.card,
            styles.back,
            {
              transform: [
                { perspective: 1000 },
                { rotateY: backRotation },
              ],
            },
          ]}
        >
          <Text style={styles.label}>TIẾNG VIỆT</Text>
          <Text style={styles.icon}>{word.icon}</Text>
          <Text style={styles.word}>{word.vi}</Text>
          <Text style={styles.hint}>Chạm để lật lại</Text>
        </Animated.View>
      </View>
    </TouchableOpacity>
  );
}

const styles = StyleSheet.create({
  container: {
    height: 290,
    marginVertical: 24,
  },
  card: {
    position: 'absolute',
    width: '100%',
    height: '100%',
    borderRadius: 28,
    alignItems: 'center',
    justifyContent: 'center',
    backfaceVisibility: 'hidden',
    padding: 20,
  },
  front: {
    backgroundColor: '#4338CA',
  },
  back: {
    backgroundColor: '#059669',
  },
  label: {
    color: '#E0E7FF',
    fontSize: 14,
    fontWeight: 'bold',
    letterSpacing: 3,
  },
  icon: {
    fontSize: 65,
    marginVertical: 15,
  },
  word: {
    color: '#FFFFFF',
    fontSize: 36,
    fontWeight: 'bold',
    textAlign: 'center',
  },
  hint: {
    color: '#E0E7FF',
    fontSize: 14,
    marginTop: 20,
  },
});
```

4. ProgressBar.js

Hiển thị tiến độ học tập, ví dụ 3/10 thẻ.

Tính tỷ lệ phần trăm tiến độ.

Sử dụng Animated.timing để tạo hiệu ứng thay đổi chiều dài thanh tiến độ.

Giúp người dùng theo dõi quá trình học tập.

```
import React, { useEffect, useRef } from 'react';
import {
  View, Text, StyleSheet, Animated
} from 'react-native';

export default function ProgressBar({ current, total }) {
  const progress = useRef(new Animated.Value(0)).current;
  const percent = total > 0 ? current / total * 100 : 0;

  useEffect(() => {
    Animated.timing(progress, {
      toValue: percent,
      duration: 350,
      useNativeDriver: false,
    }).start();
  }, [percent, progress]);

  const width = progress.interpolate({
    inputRange: [0, 100],
    outputRange: ['0%', '100%'],
  });

  return (
    <View style={styles.container}>
      <View style={styles.row}>
        <Text style={styles.label}>Tiến độ học tập</Text>
        <Text style={styles.number}>
          {current}/{total} thẻ
        </Text>
      </View>

      <View style={styles.track}>
        <Animated.View style={[styles.fill, { width }]} />
      </View>

      <Text style={styles.percent}>
        {Math.round(percent)}%
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    marginTop: 20,
  },
  row: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    marginBottom: 12,
  },
  label: {
    fontSize: 15,
    fontWeight: 'bold',
    color: '#334155',
  },
  number: {
    fontWeight: 'bold',
    color: '#4338CA',
  },
  track: {
    height: 12,
    backgroundColor: '#E0E7FF',
    borderRadius: 10,
    overflow: 'hidden',
  },
  fill: {
    height: '100%',
    backgroundColor: '#6366F1',
    borderRadius: 10,
  },
  percent: {
    textAlign: 'right',
    marginTop: 8,
    color: '#6366F1',
    fontWeight: 'bold',
  },
});
```

5. StudyControls.js

Hiển thị các nút điều khiển học tập.

Nút Quay lại: trở về thẻ trước.

Nút Tiếp theo: chuyển sang thẻ kế tiếp.

Nút Đã nhớ: đánh dấu từ vựng đã ghi nhớ.

Nút Cần ôn tập: đánh dấu từ chưa ghi nhớ.

Nút Hoàn thành: chuyển đến màn hình kết quả.

```
import React from 'react';
import {
  View, Text, StyleSheet, TouchableOpacity
} from 'react-native';

export default function StudyControls({
  onPrevious,
  onNext,
  onRemember,
  onReview,
  isFirst,
  isLast,
  status,
}) {
  return (
    <View>
      <View style={styles.row}>
        <TouchableOpacity
          style={[
            styles.button,
            styles.remember,
            status === 'remember' && styles.selected,
          ]}
          onPress={onRemember}
        >
          <Text style={styles.text}>✓ Đã nhớ</Text>
        </TouchableOpacity>

        <TouchableOpacity
          style={[
            styles.button,
            styles.review,
            status === 'review' && styles.selected,
          ]}
          onPress={onReview}
        >
          <Text style={styles.text}>↻ Cần ôn tập</Text>
        </TouchableOpacity>
      </View>

      <View style={styles.row}>
        <TouchableOpacity
          disabled={isFirst}
          style={[
            styles.button,
            styles.previous,
            isFirst && styles.disabled,
          ]}
          onPress={onPrevious}
        >
          <Text style={styles.text}>← Quay lại</Text>
        </TouchableOpacity>

        <TouchableOpacity
          style={[styles.button, styles.next]}
          onPress={onNext}
        >
          <Text style={styles.text}>
            {isLast ? 'Hoàn thành ✓' : 'Tiếp theo →'}
          </Text>
        </TouchableOpacity>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  row: {
    flexDirection: 'row',
    marginBottom: 14,
  },
  button: {
    flex: 1,
    paddingVertical: 17,
    paddingHorizontal: 5,
    borderRadius: 15,
    alignItems: 'center',
    justifyContent: 'center',
    marginHorizontal: 4,
    borderWidth: 2,
    borderColor: 'transparent',
  },
  remember: {
    backgroundColor: '#059669',
  },
  review: {
    backgroundColor: '#EA580C',
  },
  previous: {
    backgroundColor: '#64748B',
  },
  next: {
    backgroundColor: '#4338CA',
  },
  disabled: {
    opacity: 0.35,
  },
  selected: {
    borderColor: '#172554',
  },
  text: {
    color: '#FFFFFF',
    fontWeight: 'bold',
    fontSize: 15,
    textAlign: 'center',
  },
});
```

6. ResultSummary.js

Hiển thị kết quả sau khi hoàn thành bộ từ vựng.

Thống kê số từ đã nhớ và số từ cần ôn tập.

Tính tỷ lệ phần trăm ghi nhớ.

Sử dụng Animated.spring để tạo hiệu ứng phóng to.

Sử dụng Animated.parallel để kết hợp nhiều hiệu ứng chuyển động.

Cho phép người dùng học lại hoặc quay về trang chủ.

```
import React, { useEffect, useRef } from 'react';
import {
  View, Text, StyleSheet,
  Animated, TouchableOpacity
} from 'react-native';

export default function ResultSummary({
  remembered,
  review,
  total,
  onRestart,
  onHome,
}) {
  const scale = useRef(new Animated.Value(0)).current;
  const opacity = useRef(new Animated.Value(0)).current;

  useEffect(() => {
    Animated.parallel([
      Animated.spring(scale, {
        toValue: 1,
        friction: 5,
        useNativeDriver: true,
      }),
      Animated.timing(opacity, {
        toValue: 1,
        duration: 600,
        useNativeDriver: true,
      }),
    ]).start();
  }, [scale, opacity]);

  const percent = total > 0
    ? Math.round(remembered / total * 100)
    : 0;

  return (
    <Animated.View
      style={[
        styles.container,
        { opacity, transform: [{ scale }] },
      ]}
    >
      <Text style={styles.icon}>🏆</Text>
      <Text style={styles.title}>Chúc mừng!</Text>
      <Text style={styles.subtitle}>
        Bạn đã hoàn thành bộ từ vựng
      </Text>

      <Text style={styles.percent}>{percent}%</Text>
      <Text style={styles.subtitle}>Tỷ lệ ghi nhớ</Text>

      <View style={styles.result}>
        <Text style={styles.green}>
          Đã nhớ: {remembered} từ
        </Text>
        <Text style={styles.orange}>
          Cần ôn tập: {review} từ
        </Text>
        <Text style={styles.total}>
          Tổng số: {total} từ
        </Text>
      </View>

      <TouchableOpacity
        style={styles.button}
        onPress={onRestart}
      >
        <Text style={styles.buttonText}>Học lại</Text>
      </TouchableOpacity>

      <TouchableOpacity
        style={[styles.button, styles.home]}
        onPress={onHome}
      >
        <Text style={styles.buttonText}>Về trang chủ</Text>
      </TouchableOpacity>
    </Animated.View>
  );
}

const styles = StyleSheet.create({
  container: {
    backgroundColor: '#FFFFFF',
    borderRadius: 28,
    padding: 25,
    alignItems: 'center',
    marginTop: 30,
    elevation: 5,
  },
  icon: {
    fontSize: 85,
  },
  title: {
    fontSize: 32,
    fontWeight: 'bold',
    color: '#4338CA',
    marginTop: 10,
  },
  subtitle: {
    fontSize: 15,
    color: '#64748B',
    textAlign: 'center',
    marginVertical: 8,
  },
  percent: {
    fontSize: 52,
    fontWeight: 'bold',
    color: '#059669',
    marginTop: 15,
  },
  result: {
    width: '100%',
    backgroundColor: '#F1F5F9',
    padding: 20,
    borderRadius: 18,
    marginVertical: 22,
  },
  green: {
    color: '#059669',
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 12,
  },
  orange: {
    color: '#EA580C',
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 12,
  },
  total: {
    color: '#334155',
    fontSize: 18,
    fontWeight: 'bold',
  },
  button: {
    backgroundColor: '#4338CA',
    padding: 16,
    borderRadius: 14,
    width: '100%',
    marginBottom: 12,
    alignItems: 'center',
  },
  home: {
    backgroundColor: '#64748B',
  },
  buttonText: {
    color: '#FFFFFF',
    fontWeight: 'bold',
    fontSize: 16,
  },
});
```

---

ket qua

<img width="415" height="759" alt="image" src="https://github.com/user-attachments/assets/846b48e8-f32e-4301-b143-fe701325d250" />

<img width="417" height="758" alt="image" src="https://github.com/user-attachments/assets/eac878d2-4952-4909-be2d-6e06c47b7bb9" />

<img width="417" height="761" alt="image" src="https://github.com/user-attachments/assets/f27b570a-b225-47b4-b00a-a1154266b08f" />
