link bai tap

https://snack.expo.dev/@doanmainhatanh/gpsapp

**App:** Quản lý trạng thái, dữ liệu và toàn bộ hoạt động của ứng dụng.
**LocationCard:** Hiển thị kinh độ, vĩ độ, độ chính xác và thời gian ghi nhận vị trí.
**JourneyCard:** Hiển thị tổng quãng đường, số tọa độ và trạng thái hành trình.
**ActionButton:** Xây dựng các nút thao tác dùng chung trong ứng dụng.
**HistoryCard:** Hiển thị, sao chép và xóa lịch sử hành trình.

```

import React, { useState, useEffect, useRef } from 'react';
import {
  View,
  Text,
  StyleSheet,
  TouchableOpacity,
  ScrollView,
  Alert,
  AppState,
  StatusBar,
  SafeAreaView,
} from 'react-native';

import * as Location from 'expo-location';
import * as Clipboard from 'expo-clipboard';
import AsyncStorage from '@react-native-async-storage/async-storage';

const STORAGE_KEY = 'GPS_APP_HISTORY';

// Tính khoảng cách giữa hai tọa độ bằng Haversine
function calculateDistance(a, b) {
  const R = 6371;
  const rad = (value) => (value * Math.PI) / 180;

  const dLat = rad(b.latitude - a.latitude);
  const dLon = rad(b.longitude - a.longitude);

  const h =
    Math.sin(dLat / 2) ** 2 +
    Math.cos(rad(a.latitude)) *
      Math.cos(rad(b.latitude)) *
      Math.sin(dLon / 2) ** 2;

  return 2 * R * Math.asin(Math.sqrt(Math.min(1, h)));
}

// Component hiển thị vị trí
function LocationCard({ location, permission }) {
  return (
    <View style={styles.card}>
      <Text style={styles.cardTitle}>📍 Vị trí hiện tại</Text>

      <Text style={styles.status}>
        {permission ? '● Đã cấp quyền GPS' : '● Chưa cấp quyền GPS'}
      </Text>

      <View style={styles.line} />

      <Text style={styles.label}>Vĩ độ</Text>
      <Text style={styles.value}>
        {location
          ? location.coords.latitude.toFixed(6)
          : 'Chưa xác định'}
      </Text>

      <Text style={styles.label}>Kinh độ</Text>
      <Text style={styles.value}>
        {location
          ? location.coords.longitude.toFixed(6)
          : 'Chưa xác định'}
      </Text>

      <Text style={styles.label}>Độ chính xác</Text>
      <Text style={styles.value}>
        {location?.coords.accuracy != null
          ? location.coords.accuracy.toFixed(1) + ' m'
          : '--'}
      </Text>

      <Text style={styles.label}>Thời gian ghi nhận</Text>
      <Text style={styles.value}>
        {location
          ? new Date(location.timestamp).toLocaleString('vi-VN')
          : '--'}
      </Text>
    </View>
  );
}

// Component hiển thị quãng đường
function JourneyCard({ distance, tracking, points }) {
  return (
    <View style={styles.distanceCard}>
      <Text style={styles.label}>QUÃNG ĐƯỜNG DI CHUYỂN</Text>

      <Text style={styles.distance}>
        {distance.toFixed(3)}
        <Text style={styles.unit}> km</Text>
      </Text>

      <Text style={styles.status}>
        {tracking
          ? '● Đang theo dõi hành trình'
          : '○ Chưa theo dõi hành trình'}
      </Text>

      <Text style={styles.label}>
        Số tọa độ ghi nhận: {points}
      </Text>
    </View>
  );
}

// Component nút thao tác
function ActionButton({ title, onPress, color, disabled }) {
  return (
    <TouchableOpacity
      disabled={disabled}
      onPress={onPress}
      style={[
        styles.button,
        {
          backgroundColor: color,
          opacity: disabled ? 0.4 : 1,
        },
      ]}
    >
      <Text style={styles.buttonText}>{title}</Text>
    </TouchableOpacity>
  );
}

// Component lịch sử
function HistoryCard({ item, onCopy, onDelete }) {
  return (
    <View style={styles.card}>
      <Text style={styles.cardTitle}>🛣️ Hành trình GPS</Text>

      <Text style={styles.historyDistance}>
        {item.distance.toFixed(3)} km
      </Text>

      <Text style={styles.historyText}>
        Bắt đầu: {new Date(item.start).toLocaleString('vi-VN')}
      </Text>

      <Text style={styles.historyText}>
        Kết thúc: {new Date(item.end).toLocaleString('vi-VN')}
      </Text>

      <Text style={styles.historyText}>
        Thời lượng: {Math.round((item.end - item.start) / 1000)} giây
      </Text>

      <Text style={styles.historyText}>
        Số tọa độ: {item.points.length}
      </Text>

      <ActionButton
        title="📋 Sao chép hành trình"
        color="#10B981"
        onPress={() => onCopy(item)}
      />

      <ActionButton
        title="🗑 Xóa hành trình"
        color="#DC2626"
        onPress={() => onDelete(item.id)}
      />
    </View>
  );
}

export default function App() {
  const [location, setLocation] = useState(null);
  const [permission, setPermission] = useState(false);
  const [tracking, setTracking] = useState(false);
  const [distance, setDistance] = useState(0);
  const [pointCount, setPointCount] = useState(0);
  const [history, setHistory] = useState([]);
  const [ready, setReady] = useState(false);
  const [busy, setBusy] = useState(false);

  const watcher = useRef(null);
  const trackingRef = useRef(false);
  const distanceRef = useRef(0);
  const pointsRef = useRef([]);
  const lastPoint = useRef(null);
  const startTime = useRef(0);
  const historyRef = useRef([]);
  const watchVersion = useRef(0);

  // Đọc lịch sử đã lưu
  const loadHistory = async () => {
    try {
      const data = await AsyncStorage.getItem(STORAGE_KEY);

      if (data) {
        const parsed = JSON.parse(data);
        historyRef.current = parsed;
        setHistory(parsed);
      }

      setReady(true);
    } catch (error) {
      Alert.alert('Lỗi', 'Không thể đọc lịch sử hành trình.');
    }
  };

  // Lưu lịch sử vào bộ nhớ thiết bị
  const saveHistory = async (data) => {
    await AsyncStorage.setItem(
      STORAGE_KEY,
      JSON.stringify(data)
    );

    historyRef.current = data;
    setHistory(data);
  };

  // Xin quyền truy cập vị trí
  const requestPermission = async () => {
    try {
      const result =
        await Location.requestForegroundPermissionsAsync();

      const granted = result.status === 'granted';
      setPermission(granted);

      if (!granted) {
        Alert.alert(
          'Quyền vị trí bị từ chối',
          'Vui lòng cấp quyền vị trí trong phần Cài đặt điện thoại để sử dụng GPSApp.'
        );

        return false;
      }

      const enabled = await Location.hasServicesEnabledAsync();

      if (!enabled) {
        Alert.alert(
          'GPS chưa bật',
          'Vui lòng bật dịch vụ định vị trên điện thoại.'
        );

        return false;
      }

      const current =
        await Location.getCurrentPositionAsync({
          accuracy: Location.Accuracy.High,
        });

      setLocation(current);
      return true;
    } catch (error) {
      Alert.alert('Lỗi GPS', 'Không thể lấy vị trí thiết bị.');
      return false;
    }
  };

  // Dừng theo dõi vị trí
  const stopWatcher = () => {
    watchVersion.current += 1;

    if (watcher.current) {
      watcher.current.remove();
      watcher.current = null;
    }
  };

  // Theo dõi thay đổi vị trí
  const startWatcher = async () => {
    stopWatcher();
    const version = watchVersion.current;

    const subscription = await Location.watchPositionAsync(
      {
        accuracy: Location.Accuracy.High,
        timeInterval: 2000,
        distanceInterval: 5,
      },
      (newLocation) => {
        if (
          !trackingRef.current ||
          AppState.currentState !== 'active' ||
          version !== watchVersion.current
        ) {
          return;
        }

        setLocation(newLocation);

        // Bỏ qua tọa độ có sai số quá lớn
        if (
          newLocation.coords.accuracy != null &&
          newLocation.coords.accuracy > 50
        ) {
          return;
        }

        const point = {
          latitude: newLocation.coords.latitude,
          longitude: newLocation.coords.longitude,
          timestamp: newLocation.timestamp,
        };

        if (lastPoint.current) {
          const delta = calculateDistance(
            lastPoint.current,
            point
          );

          // Hạn chế cộng sai số GPS khi đứng yên
          if (delta < 0.005) {
            return;
          }

          distanceRef.current += delta;
        }

        pointsRef.current.push(point);
        lastPoint.current = point;

        setDistance(distanceRef.current);
        setPointCount(pointsRef.current.length);
      }
    );

    if (
      version !== watchVersion.current ||
      !trackingRef.current ||
      AppState.currentState !== 'active'
    ) {
      subscription.remove();
    } else {
      watcher.current = subscription;
    }
  };

  // Bắt đầu hành trình
  const startJourney = async () => {
    if (busy || trackingRef.current) return;

    setBusy(true);

    try {
      const allowed = await requestPermission();

      if (!allowed) return;

      distanceRef.current = 0;
      pointsRef.current = [];
      lastPoint.current = null;
      startTime.current = Date.now();

      setDistance(0);
      setPointCount(0);

      trackingRef.current = true;
      setTracking(true);

      await startWatcher();

      Alert.alert(
        'Bắt đầu thành công',
        'Ứng dụng đang theo dõi hành trình của bạn.'
      );
    } catch (error) {
      trackingRef.current = false;
      setTracking(false);
      stopWatcher();

      Alert.alert('Lỗi', 'Không thể bắt đầu hành trình.');
    } finally {
      setBusy(false);
    }
  };

  // Kết thúc và lưu hành trình
  const endJourney = async () => {
    if (!trackingRef.current || busy) return;

    setBusy(true);

    trackingRef.current = false;
    stopWatcher();
    setTracking(false);

    const item = {
      id: Date.now().toString(),
      start: startTime.current,
      end: Date.now(),
      distance: distanceRef.current,
      points: [...pointsRef.current],
    };

    try {
      await saveHistory([
        item,
        ...historyRef.current,
      ]);

      Alert.alert(
        'Hoàn thành hành trình',
        `Tổng quãng đường: ${item.distance.toFixed(3)} km.\nĐã lưu vào lịch sử.`
      );
    } catch (error) {
      trackingRef.current = true;
      setTracking(true);
      lastPoint.current = null;

      if (AppState.currentState === 'active') {
        try {
          await startWatcher();
        } catch {}
      }

      Alert.alert(
        'Lỗi lưu dữ liệu',
        'Vui lòng nhấn kết thúc để thử lưu lại.'
      );
    } finally {
      setBusy(false);
    }
  };

  // Sao chép thông tin hành trình
  const copyJourney = async (item) => {
    const content = `
GPS APP - THÔNG TIN HÀNH TRÌNH
------------------------------
Bắt đầu: ${new Date(item.start).toLocaleString('vi-VN')}
Kết thúc: ${new Date(item.end).toLocaleString('vi-VN')}
Quãng đường: ${item.distance.toFixed(3)} km
Số tọa độ: ${item.points.length}
------------------------------
    `.trim();

    try {
      await Clipboard.setStringAsync(content);

      Alert.alert(
        'Sao chép thành công',
        'Bạn có thể dán thông tin để chia sẻ.'
      );
    } catch {
      Alert.alert('Lỗi', 'Không thể sao chép.');
    }
  };

  // Xóa lịch sử có xác nhận
  const deleteJourney = (id) => {
    Alert.alert(
      'Xác nhận xóa',
      'Bạn có muốn xóa hành trình này không?',
      [
        {
          text: 'Hủy bỏ',
          style: 'cancel',
        },
        {
          text: 'Đồng ý',
          style: 'destructive',
          onPress: async () => {
            try {
              const updated = historyRef.current.filter(
                (item) => item.id !== id
              );

              await saveHistory(updated);

              Alert.alert('Thành công', 'Đã xóa hành trình.');
            } catch {
              Alert.alert('Lỗi', 'Không thể xóa hành trình.');
            }
          },
        },
      ]
    );
  };

  // Khởi tạo và xử lý AppState
  useEffect(() => {
    loadHistory();
    requestPermission();

    const subscription = AppState.addEventListener(
      'change',
      async (nextState) => {
        if (nextState !== 'active') {
          stopWatcher();
          lastPoint.current = null;
        } else if (trackingRef.current) {
          try {
            const result =
              await Location.getForegroundPermissionsAsync();

            const granted = result.status === 'granted';
            setPermission(granted);

            if (granted && trackingRef.current) {
              await startWatcher();
            } else if (!granted) {
              Alert.alert(
                'GPS bị tạm dừng',
                'Vui lòng cấp lại quyền vị trí.'
              );
            }
          } catch {
            Alert.alert(
              'Lỗi GPS',
              'Không thể tiếp tục theo dõi vị trí.'
            );
          }
        }
      }
    );

    return () => {
      trackingRef.current = false;
      stopWatcher();
      subscription.remove();
    };
  }, []);

  return (
    <SafeAreaView style={styles.container}>
      <StatusBar
        barStyle="light-content"
        backgroundColor="#07111F"
      />

      <ScrollView
        contentContainerStyle={styles.content}
        showsVerticalScrollIndicator={false}
      >
        <View style={styles.header}>
          <Text style={styles.logo}>🧭 GPS TRACKER</Text>
          <Text style={styles.subtitle}>
            THEO DÕI HÀNH TRÌNH THÔNG MINH
          </Text>
          <Text style={styles.badge}>
            REACT NATIVE • BÀI 03 • BT07
          </Text>
        </View>

        <LocationCard
          location={location}
          permission={permission}
        />

        <ActionButton
          title="📡 Cập nhật vị trí hiện tại"
          color="#2563EB"
          onPress={requestPermission}
          disabled={busy}
        />

        <JourneyCard
          distance={distance}
          tracking={tracking}
          points={pointCount}
        />

        <ActionButton
          title="▶ BẮT ĐẦU HÀNH TRÌNH"
          color="#10B981"
          onPress={startJourney}
          disabled={tracking || busy || !ready}
        />

        <ActionButton
          title="■ KẾT THÚC HÀNH TRÌNH"
          color="#DC2626"
          onPress={endJourney}
          disabled={!tracking || busy}
        />

        <Text style={styles.sectionTitle}>
          🕒 Lịch sử hành trình
        </Text>

        <Text style={styles.label}>
          Tổng số hành trình: {history.length}
        </Text>

        {history.length === 0 ? (
          <View style={styles.card}>
            <Text style={styles.empty}>
              📂 Chưa có hành trình nào
            </Text>
            <Text style={styles.emptyDescription}>
              Hãy bắt đầu hành trình đầu tiên của bạn.
            </Text>
          </View>
        ) : (
          history.map((item) => (
            <HistoryCard
              key={item.id}
              item={item}
              onCopy={copyJourney}
              onDelete={deleteJourney}
            />
          ))
        )}

        <Text style={styles.footer}>
          GPSApp © 2026
        </Text>

        <Text style={styles.footer}>
          Ứng dụng theo dõi hành trình GPS
        </Text>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#07111F',
    paddingTop: StatusBar.currentHeight || 0,
  },

  content: {
    padding: 18,
    paddingBottom: 40,
  },

  header: {
    alignItems: 'center',
    marginBottom: 25,
    marginTop: 12,
  },

  logo: {
    color: '#34F5AE',
    fontSize: 30,
    fontWeight: '900',
    letterSpacing: 1,
  },

  subtitle: {
    color: '#CBD5E1',
    fontSize: 12,
    marginTop: 8,
    fontWeight: 'bold',
    letterSpacing: 1,
    textAlign: 'center',
  },

  badge: {
    color: '#34F5AE',
    backgroundColor: '#12372E',
    padding: 9,
    borderRadius: 20,
    fontSize: 11,
    marginTop: 15,
    fontWeight: 'bold',
  },

  card: {
    backgroundColor: '#142438',
    padding: 20,
    borderRadius: 20,
    marginBottom: 15,
    borderWidth: 1,
    borderColor: '#263C53',
  },

  cardTitle: {
    color: '#FFFFFF',
    fontSize: 21,
    fontWeight: 'bold',
    marginBottom: 12,
  },

  status: {
    color: '#34F5AE',
    fontSize: 13,
    fontWeight: 'bold',
    marginVertical: 8,
  },

  line: {
    height: 1,
    backgroundColor: '#30465C',
    marginVertical: 12,
  },

  label: {
    color: '#94A3B8',
    fontSize: 14,
    marginTop: 10,
  },

  value: {
    color: '#FFFFFF',
    fontSize: 21,
    fontWeight: 'bold',
    marginTop: 5,
  },

  distanceCard: {
    backgroundColor: '#102B30',
    borderColor: '#34F5AE',
    borderWidth: 1,
    padding: 25,
    borderRadius: 22,
    alignItems: 'center',
    marginVertical: 15,
  },

  distance: {
    color: '#34F5AE',
    fontSize: 52,
    fontWeight: '900',
    marginVertical: 12,
  },

  unit: {
    fontSize: 23,
  },

  button: {
    paddingVertical: 17,
    paddingHorizontal: 12,
    borderRadius: 14,
    alignItems: 'center',
    marginVertical: 6,
  },

  buttonText: {
    color: '#FFFFFF',
    fontWeight: 'bold',
    fontSize: 15,
    textAlign: 'center',
  },

  sectionTitle: {
    color: '#FFFFFF',
    fontSize: 24,
    fontWeight: 'bold',
    marginTop: 25,
  },

  historyDistance: {
    color: '#34F5AE',
    fontSize: 30,
    fontWeight: '900',
    marginBottom: 12,
  },

  historyText: {
    color: '#CBD5E1',
    fontSize: 14,
    lineHeight: 25,
  },

  empty: {
    color: '#CBD5E1',
    textAlign: 'center',
    fontSize: 18,
    fontWeight: 'bold',
    marginTop: 10,
  },

  emptyDescription: {
    color: '#94A3B8',
    textAlign: 'center',
    marginTop: 10,
  },

  footer: {
    color: '#64748B',
    textAlign: 'center',
    fontSize: 12,
    marginTop: 10,
  },
});

```

ket qua

<img width="420" height="757" alt="image" src="https://github.com/user-attachments/assets/6edb59e9-48ee-4723-86ca-43e5d40fa94b" />

<img width="417" height="759" alt="image" src="https://github.com/user-attachments/assets/244e5954-5486-4605-88c8-fe025bc29f60" />

<img width="416" height="756" alt="image" src="https://github.com/user-attachments/assets/a469f633-25c9-424d-818d-6a30aa9d068d" />
