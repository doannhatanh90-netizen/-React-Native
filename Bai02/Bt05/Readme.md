Link ứng dụng Expo

https://snack.expo.dev/@doanmainhatanh/animateapp

App.js

- Quản lý trạng thái tiến độ bằng useState.
- Xử lý bắt đầu, cập nhật và đặt lại mục tiêu.
- Kết nối các component trong ứng dụng.

```

import React, { useState } from 'react';
import {
  View,
  Text,
  StyleSheet,
  SafeAreaView,
  StatusBar,
  ScrollView,
} from 'react-native';

import ProgressCard from './components/ProgressCard';
import ActionButton from './components/ActionButton';
import AnimatedMessage from './components/AnimatedMessage';

export default function App() {
  const [progress, setProgress] = useState(0);
  const [started, setStarted] = useState(false);

  const handleStart = () => {
    if (!started) {
      setStarted(true);
      setProgress(20);
    } else {
      setProgress((prev) => Math.min(prev + 20, 100));
    }
  };

  const handleReset = () => {
    setProgress(0);
    setStarted(false);
  };

  return (
    <SafeAreaView style={styles.container}>
      <StatusBar
        barStyle="light-content"
        backgroundColor="#101426"
      />

      <ScrollView contentContainerStyle={styles.content}>
        <View style={styles.header}>
          <View style={styles.logo}>
            <Text style={styles.logoText}>⚡</Text>
          </View>

          <View>
            <Text style={styles.brand}>FocusUp</Text>
            <Text style={styles.slogan}>
              NÂNG CẤP BẢN THÂN MỖI NGÀY
            </Text>
          </View>
        </View>

        <Text style={styles.title}>
          Chinh phục mục tiêu! 🚀
        </Text>

        <Text style={styles.description}>
          Mỗi bước nhỏ hôm nay tạo nên thành công ngày mai.
        </Text>

        <View style={styles.info}>
          <Text style={styles.infoTitle}>🔥 THỬ THÁCH HỌC TẬP</Text>
          <Text style={styles.infoText}>
            Hoàn thành 5 nhiệm vụ để đạt mục tiêu hôm nay.
          </Text>
        </View>

        <ProgressCard progress={progress} />

        <AnimatedMessage
          visible={progress === 100}
        />

        <ActionButton
          title={
            progress === 100
              ? '✓ Đã hoàn thành'
              : started
              ? 'Cập nhật tiến độ +20%'
              : '▶ Bắt đầu học tập'
          }
          onPress={handleStart}
          disabled={progress === 100}
        />

        <ActionButton
          title="↻ Đặt lại mục tiêu"
          onPress={handleReset}
          secondary
        />

        <View style={styles.footer}>
          <Text style={styles.footerTitle}>
            FOCUSUP • ANIMATEAPP
          </Text>
          <Text style={styles.footerText}>
            Đoàn Mai Nhật Anh
          </Text>
          <Text style={styles.footerText}>
            React Native • Bài 02 - BT05
          </Text>
        </View>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#101426',
  },
  content: {
    padding: 24,
    paddingTop: 45,
    paddingBottom: 35,
  },
  header: {
    flexDirection: 'row',
    alignItems: 'center',
    marginBottom: 35,
  },
  logo: {
    width: 55,
    height: 55,
    borderRadius: 18,
    backgroundColor: '#7956ED',
    alignItems: 'center',
    justifyContent: 'center',
    marginRight: 13,
  },
  logoText: {
    fontSize: 30,
  },
  brand: {
    color: '#FFFFFF',
    fontSize: 27,
    fontWeight: '900',
  },
  slogan: {
    color: '#A996FF',
    fontSize: 9,
    fontWeight: '700',
    letterSpacing: 1,
  },
  title: {
    color: '#FFFFFF',
    fontSize: 30,
    fontWeight: '900',
    marginBottom: 10,
  },
  description: {
    color: '#A5ABC4',
    fontSize: 15,
    lineHeight: 23,
    marginBottom: 25,
  },
  info: {
    backgroundColor: '#292044',
    borderRadius: 18,
    padding: 17,
    marginBottom: 20,
    borderWidth: 1,
    borderColor: '#514078',
  },
  infoTitle: {
    color: '#C7B6FF',
    fontSize: 13,
    fontWeight: '800',
    marginBottom: 8,
  },
  infoText: {
    color: '#D6D1E9',
    fontSize: 13,
    lineHeight: 20,
  },
  footer: {
    alignItems: 'center',
    marginTop: 35,
  },
  footerTitle: {
    color: '#A996FF',
    fontSize: 12,
    fontWeight: '800',
    letterSpacing: 2,
    marginBottom: 8,
  },
  footerText: {
    color: '#858BA5',
    fontSize: 12,
    marginBottom: 5,
  },
});
```

ProgressCard.js

- Hiển thị tên mục tiêu học tập.
- Hiển thị phần trăm và số nhiệm vụ hoàn thành.
- Tạo hiệu ứng thay đổi chiều rộng thanh tiến độ.

```

import React, { useEffect, useRef } from 'react';
import {
  View,
  Text,
  StyleSheet,
  Animated,
} from 'react-native';

export default function ProgressCard({ progress }) {
  const animation = useRef(
    new Animated.Value(0)
  ).current;

  useEffect(() => {
    Animated.timing(animation, {
      toValue: progress,
      duration: 650,
      useNativeDriver: false,
    }).start();
  }, [progress, animation]);

  const width = animation.interpolate({
    inputRange: [0, 100],
    outputRange: ['0%', '100%'],
  });

  return (
    <View style={styles.card}>
      <View style={styles.header}>
        <Text style={styles.label}>
          MỤC TIÊU HÔM NAY
        </Text>
        <Text style={styles.icon}>🎓</Text>
      </View>

      <Text style={styles.title}>
        Học React Native
      </Text>

      <Text style={styles.description}>
        Phát triển kỹ năng lập trình ứng dụng
      </Text>

      <View style={styles.progressInfo}>
        <Text style={styles.percent}>
          {progress}%
        </Text>

        <Text style={styles.tasks}>
          {progress / 20}/5 nhiệm vụ
        </Text>
      </View>

      <View style={styles.progressBackground}>
        <Animated.View
          style={[
            styles.progressBar,
            {
              width,
              backgroundColor:
                progress === 100
                  ? '#2DD4BF'
                  : '#9875FF',
            },
          ]}
        />
      </View>

      <View style={styles.steps}>
        {[1, 2, 3, 4, 5].map((step) => (
          <View
            key={step}
            style={[
              styles.step,
              progress >= step * 20 &&
                styles.activeStep,
            ]}
          >
            <Text style={styles.stepText}>
              {progress >= step * 20 ? '✓' : step}
            </Text>
          </View>
        ))}
      </View>

      <Text style={styles.message}>
        {progress === 100
          ? '🎉 Bạn đã chinh phục mục tiêu!'
          : progress === 0
          ? 'Hãy bắt đầu hành trình của bạn!'
          : '🔥 Bạn đang làm rất tốt!'}
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: '#20253D',
    borderRadius: 25,
    padding: 23,
    marginBottom: 20,
    borderWidth: 1,
    borderColor: '#353A53',
  },
  header: {
    flexDirection: 'row',
    alignItems: 'center',
    justifyContent: 'space-between',
    marginBottom: 15,
  },
  label: {
    color: '#BCAEFF',
    fontSize: 12,
    fontWeight: '800',
    letterSpacing: 1,
  },
  icon: {
    fontSize: 28,
  },
  title: {
    color: '#FFFFFF',
    fontSize: 24,
    fontWeight: '800',
    marginBottom: 7,
  },
  description: {
    color: '#A5ABC4',
    fontSize: 13,
    lineHeight: 20,
  },
  progressInfo: {
    flexDirection: 'row',
    alignItems: 'flex-end',
    justifyContent: 'space-between',
    marginTop: 25,
    marginBottom: 12,
  },
  percent: {
    color: '#A996FF',
    fontSize: 43,
    fontWeight: '900',
  },
  tasks: {
    color: '#C4C8DA',
    fontSize: 13,
    marginBottom: 8,
  },
  progressBackground: {
    height: 13,
    backgroundColor: '#353A53',
    borderRadius: 20,
    overflow: 'hidden',
  },
  progressBar: {
    height: '100%',
    borderRadius: 20,
  },
  steps: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    marginTop: 20,
  },
  step: {
    width: 34,
    height: 34,
    borderRadius: 12,
    backgroundColor: '#353A53',
    justifyContent: 'center',
    alignItems: 'center',
  },
  activeStep: {
    backgroundColor: '#7956ED',
  },
  stepText: {
    color: '#FFFFFF',
    fontWeight: '800',
  },
  message: {
    color: '#C4C8DA',
    fontSize: 13,
    marginTop: 20,
    textAlign: 'center',
  },
});
```

ActionButton.js

- Xây dựng nút bấm dùng chung.
- Tiếp nhận sự kiện nhấn nút.
- Tạo hiệu ứng thu nhỏ và phóng to khi tương tác.

```

import React, { useRef } from 'react';
import {
  Animated,
  Pressable,
  Text,
  StyleSheet,
} from 'react-native';

export default function ActionButton({
  title,
  onPress,
  secondary = false,
  disabled = false,
}) {
  const scale = useRef(
    new Animated.Value(1)
  ).current;

  const handlePressIn = () => {
    Animated.spring(scale, {
      toValue: 0.92,
      useNativeDriver: true,
    }).start();
  };

  const handlePressOut = () => {
    Animated.spring(scale, {
      toValue: 1,
      friction: 4,
      useNativeDriver: true,
    }).start();
  };

  return (
    <Animated.View
      style={{
        transform: [{ scale }],
        marginBottom: 13,
      }}
    >
      <Pressable
        onPress={onPress}
        onPressIn={handlePressIn}
        onPressOut={handlePressOut}
        disabled={disabled}
        style={[
          styles.button,
          secondary && styles.secondary,
          disabled && styles.completed,
        ]}
      >
        <Text style={styles.text}>
          {title}
        </Text>
      </Pressable>
    </Animated.View>
  );
}

const styles = StyleSheet.create({
  button: {
    backgroundColor: '#7956ED',
    paddingVertical: 18,
    paddingHorizontal: 15,
    borderRadius: 17,
    alignItems: 'center',
    justifyContent: 'center',
    shadowColor: '#7956ED',
    shadowOffset: {
      width: 0,
      height: 5,
    },
    shadowOpacity: 0.3,
    shadowRadius: 10,
    elevation: 5,
  },
  secondary: {
    backgroundColor: '#20253D',
    borderWidth: 1,
    borderColor: '#454B68',
    elevation: 0,
    shadowOpacity: 0,
  },
  completed: {
    backgroundColor: '#0D9488',
  },
  text: {
    color: '#FFFFFF',
    fontSize: 16,
    fontWeight: '800',
  },
});
```

AnimatedMessage.js

- Hiển thị thông báo khi đạt 100% tiến độ.
- Kết hợp hiệu ứng xuất hiện, phóng to và di chuyển.
- Tạo động lực cho người dùng sau khi hoàn thành mục tiêu.

```

import React, { useEffect, useRef } from 'react';
import {
  Animated,
  Text,
  StyleSheet,
} from 'react-native';

export default function AnimatedMessage({ visible }) {
  const opacity = useRef(
    new Animated.Value(0)
  ).current;

  const scale = useRef(
    new Animated.Value(0.5)
  ).current;

  const translateY = useRef(
    new Animated.Value(40)
  ).current;

  useEffect(() => {
    if (visible) {
      Animated.parallel([
        Animated.timing(opacity, {
          toValue: 1,
          duration: 600,
          useNativeDriver: true,
        }),

        Animated.spring(scale, {
          toValue: 1,
          friction: 4,
          tension: 70,
          useNativeDriver: true,
        }),

        Animated.timing(translateY, {
          toValue: 0,
          duration: 600,
          useNativeDriver: true,
        }),
      ]).start();
    } else {
      opacity.setValue(0);
      scale.setValue(0.5);
      translateY.setValue(40);
    }
  }, [visible, opacity, scale, translateY]);

  if (!visible) return null;

  return (
    <Animated.View
      style={[
        styles.message,
        {
          opacity,
          transform: [
            { scale },
            { translateY },
          ],
        },
      ]}
    >
      <Text style={styles.icon}>🏆</Text>

      <Text style={styles.title}>
        CHÚC MỪNG!
      </Text>

      <Text style={styles.subtitle}>
        Mục tiêu đã hoàn thành
      </Text>

      <Text style={styles.description}>
        Bạn đã hoàn thành 100% nhiệm vụ học tập
        hôm nay. Hãy tiếp tục phát huy!
      </Text>

      <Text style={styles.reward}>
        ⭐ +100 ĐIỂM THÀNH TÍCH
      </Text>
    </Animated.View>
  );
}

const styles = StyleSheet.create({
  message: {
    backgroundColor: '#123A36',
    borderRadius: 24,
    borderWidth: 1,
    borderColor: '#2DD4BF',
    padding: 22,
    marginBottom: 20,
    alignItems: 'center',
  },
  icon: {
    fontSize: 55,
    marginBottom: 10,
  },
  title: {
    color: '#5EEAD4',
    fontSize: 27,
    fontWeight: '900',
    letterSpacing: 2,
  },
  subtitle: {
    color: '#FFFFFF',
    fontSize: 18,
    fontWeight: '800',
    marginTop: 8,
  },
  description: {
    color: '#B5DDD7',
    fontSize: 14,
    lineHeight: 22,
    textAlign: 'center',
    marginTop: 10,
  },
  reward: {
    color: '#FCD34D',
    fontSize: 13,
    fontWeight: '900',
    marginTop: 18,
  },
});
```

hien thi cuoi cung

<img width="416" height="689" alt="image" src="https://github.com/user-attachments/assets/c3857506-494d-4bab-9c5e-4437b278bcbc" />

<img width="412" height="688" alt="image" src="https://github.com/user-attachments/assets/07749dd0-6698-42da-88d8-0d5d5c78033b" />

<img width="405" height="691" alt="image" src="https://github.com/user-attachments/assets/678f19da-a00f-4b4a-9e76-45a4162fa093" />
