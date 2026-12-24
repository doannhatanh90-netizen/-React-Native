link bai tap

https://snack.expo.dev/@doanmainhatanh/devicestateapp

```
import React, { useEffect, useRef, useState } from 'react';

import {
  View,
  Text,
  StyleSheet,
  AppState,
  ScrollView,
  SafeAreaView,
  StatusBar,
} from 'react-native';

import NetInfo from '@react-native-community/netinfo';

// Lấy thời gian hiện tại
const getTime = () => {
  return new Date().toLocaleTimeString('vi-VN');
};

// Chuyển trạng thái sang tiếng Việt
const getAppStatus = (state) => {
  switch (state) {
    case 'active':
      return 'Đang hoạt động';
    case 'background':
      return 'Đang chạy nền';
    case 'inactive':
      return 'Tạm ngưng hoạt động';
    default:
      return 'Đang kiểm tra';
  }
};

// Chuyển loại mạng sang tiếng Việt
const getNetworkType = (type) => {
  switch (type) {
    case 'wifi':
      return 'Wi-Fi';
    case 'cellular':
      return 'Dữ liệu di động';
    case 'ethernet':
      return 'Mạng Ethernet';
    case 'none':
      return 'Không có mạng';
    case 'vpn':
      return 'VPN';
    default:
      return 'Chưa xác định';
  }
};

// Component hiển thị trạng thái ứng dụng
function AppStatusCard({ appState }) {
  return (
    <View style={styles.card}>
      <Text style={styles.label}>
        TRẠNG THÁI ỨNG DỤNG
      </Text>

      <Text style={styles.appStatus}>
        📱 {getAppStatus(appState)}
      </Text>

      <Text style={styles.description}>
        AppState: {appState || 'Đang kiểm tra'}
      </Text>
    </View>
  );
}

// Component hiển thị trạng thái mạng
function NetworkCard({ connected, networkType }) {
  const color =
    connected === null
      ? '#94A3B8'
      : connected
      ? '#4ADE80'
      : '#F87171';

  return (
    <View
      style={[
        styles.card,
        {
          backgroundColor:
            connected === null
              ? '#142239'
              : connected
              ? '#063529'
              : '#431C26',
          borderColor: color,
        },
      ]}
    >
      <Text style={[styles.label, { color }]}>
        TRẠNG THÁI KẾT NỐI MẠNG
      </Text>

      <Text style={[styles.networkStatus, { color }]}>
        {connected === null
          ? '⏳ Đang kiểm tra'
          : connected
          ? '🟢 Đã kết nối'
          : '🔴 Mất kết nối'}
      </Text>

      <Text style={styles.description}>
        Loại mạng: {getNetworkType(networkType)}
      </Text>
    </View>
  );
}

// Component hiển thị thời gian
function TimeCard({ title, time, icon, color }) {
  return (
    <View style={styles.timeCard}>
      <Text style={{ fontSize: 25 }}>{icon}</Text>

      <Text style={styles.timeLabel}>
        {title}
      </Text>

      <Text style={[styles.timeValue, { color }]}>
        {time}
      </Text>
    </View>
  );
}

// Component hiển thị lịch sử
function HistoryCard({ history }) {
  return (
    <View style={styles.card}>
      <Text style={styles.historyTitle}>
        📋 Lịch sử sự kiện
      </Text>

      <Text style={styles.description}>
        Hiển thị 5 sự kiện gần nhất
      </Text>

      {history.map((item) => (
        <View key={item.id} style={styles.historyItem}>
          <View
            style={[
              styles.dot,
              { backgroundColor: item.color },
            ]}
          />

          <View style={{ flex: 1 }}>
            <Text style={styles.eventText}>
              {item.message}
            </Text>

            <Text style={styles.eventTime}>
              {item.time}
            </Text>
          </View>
        </View>
      ))}
    </View>
  );
}

// Component chính
export default function App() {
  const appStateRef = useRef(AppState.currentState);
  const networkRef = useRef(null);
  const eventId = useRef(0);

  const [appState, setAppState] = useState(
    AppState.currentState
  );

  const [connected, setConnected] = useState(null);
  const [networkType, setNetworkType] = useState('unknown');

  const [backgroundTime, setBackgroundTime] =
    useState('Chưa có');

  const [foregroundTime, setForegroundTime] =
    useState('Chưa có');

  const [history, setHistory] = useState([]);

  // Thêm sự kiện và giới hạn 5 sự kiện
  const addEvent = (message, color) => {
    const newEvent = {
      id: ++eventId.current,
      message,
      color,
      time: getTime(),
    };

    setHistory((previous) =>
      [newEvent, ...previous].slice(0, 5)
    );
  };

  useEffect(() => {
    addEvent(
      'Khởi động ứng dụng',
      '#38BDF8'
    );

    // Listener theo dõi trạng thái ứng dụng
    const appSubscription = AppState.addEventListener(
      'change',
      (nextAppState) => {
        const previousState = appStateRef.current;

        if (
          nextAppState === 'background' &&
          previousState !== 'background'
        ) {
          setBackgroundTime(getTime());

          addEvent(
            'Ứng dụng chuyển sang background',
            '#FBBF24'
          );
        }

        if (
          previousState !== 'active' &&
          nextAppState === 'active'
        ) {
          setForegroundTime(getTime());

          addEvent(
            'Ứng dụng quay lại foreground',
            '#38BDF8'
          );
        }

        appStateRef.current = nextAppState;
        setAppState(nextAppState);
      }
    );

    // Listener theo dõi kết nối mạng
    const unsubscribeNetwork =
      NetInfo.addEventListener((state) => {
        const isConnected =
          state.isConnected === false ||
          state.isInternetReachable === false
            ? false
            : state.isConnected;

        setConnected(isConnected);
        setNetworkType(state.type);

        if (isConnected === null) return;

        const currentNetwork =
          `${isConnected}-${state.type}`;

        if (networkRef.current !== currentNetwork) {
          networkRef.current = currentNetwork;

          if (isConnected) {
            addEvent(
              'Đã kết nối ' +
                getNetworkType(state.type),
              '#4ADE80'
            );
          } else {
            addEvent(
              'Mất kết nối mạng',
              '#F87171'
            );
          }
        }
      });

    // Hủy listener khi component unmount
    return () => {
      appSubscription.remove();
      unsubscribeNetwork();
    };
  }, []);

  return (
    <SafeAreaView style={styles.container}>
      <StatusBar
        barStyle="light-content"
        backgroundColor="#080F20"
      />

      <ScrollView
        contentContainerStyle={styles.content}
        showsVerticalScrollIndicator={false}
      >
        <View style={styles.header}>
          <Text style={styles.logo}>📡</Text>

          <Text style={styles.title}>
            DEVICE STATE
          </Text>

          <Text style={styles.subtitle}>
            HỆ THỐNG GIÁM SÁT THIẾT BỊ
          </Text>

          <Text style={styles.version}>
            THEO DÕI THỜI GIAN THỰC
          </Text>
        </View>

        <AppStatusCard appState={appState} />

        <NetworkCard
          connected={connected}
          networkType={networkType}
        />

        <View style={styles.timeRow}>
          <TimeCard
            title="Vào nền gần nhất"
            time={backgroundTime}
            icon="🌙"
            color="#FBBF24"
          />

          <TimeCard
            title="Quay lại gần nhất"
            time={foregroundTime}
            icon="☀️"
            color="#38BDF8"
          />
        </View>

        <HistoryCard history={history} />

        <Text style={styles.footer}>
          DeviceStateApp • React Native
        </Text>

        <Text style={styles.footer}>
          Bài 03 - Bài tập 05
        </Text>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#080F20',
    paddingTop: StatusBar.currentHeight || 0,
  },

  content: {
    padding: 18,
    paddingBottom: 35,
  },

  header: {
    alignItems: 'center',
    marginBottom: 25,
    marginTop: 15,
  },

  logo: {
    fontSize: 52,
    marginBottom: 8,
  },

  title: {
    fontSize: 32,
    fontWeight: '900',
    color: '#38BDF8',
    letterSpacing: 3,
  },

  subtitle: {
    color: '#CBD5E1',
    fontSize: 11,
    letterSpacing: 1.5,
    marginTop: 8,
  },

  version: {
    color: '#4ADE80',
    backgroundColor: '#12362D',
    fontSize: 10,
    fontWeight: 'bold',
    paddingHorizontal: 15,
    paddingVertical: 7,
    borderRadius: 20,
    marginTop: 15,
  },

  card: {
    backgroundColor: '#142239',
    padding: 20,
    borderRadius: 20,
    borderWidth: 1,
    borderColor: '#263A55',
    marginBottom: 15,
  },

  label: {
    color: '#94A3B8',
    fontSize: 12,
    fontWeight: 'bold',
    letterSpacing: 1,
    marginBottom: 12,
  },

  appStatus: {
    color: '#38BDF8',
    fontSize: 23,
    fontWeight: 'bold',
  },

  networkStatus: {
    fontSize: 26,
    fontWeight: 'bold',
  },

  description: {
    color: '#CBD5E1',
    fontSize: 13,
    marginTop: 10,
  },

  timeRow: {
    flexDirection: 'row',
    gap: 12,
    marginBottom: 15,
  },

  timeCard: {
    flex: 1,
    backgroundColor: '#142239',
    borderRadius: 18,
    padding: 15,
    borderWidth: 1,
    borderColor: '#263A55',
  },

  timeLabel: {
    color: '#94A3B8',
    fontSize: 12,
    marginTop: 10,
  },

  timeValue: {
    fontSize: 19,
    fontWeight: 'bold',
    marginTop: 8,
  },

  historyTitle: {
    color: '#FFFFFF',
    fontSize: 20,
    fontWeight: 'bold',
  },

  historyItem: {
    flexDirection: 'row',
    alignItems: 'center',
    borderTopWidth: 1,
    borderTopColor: '#28384D',
    paddingVertical: 14,
    marginTop: 5,
  },

  dot: {
    width: 10,
    height: 10,
    borderRadius: 5,
    marginRight: 12,
  },

  eventText: {
    color: '#F1F5F9',
    fontSize: 14,
    fontWeight: '500',
  },

  eventTime: {
    color: '#94A3B8',
    fontSize: 12,
    marginTop: 5,
  },

  footer: {
    color: '#64748B',
    textAlign: 'center',
    fontSize: 12,
    marginTop: 5,
  },
});
```

ket qua

<img width="418" height="762" alt="image" src="https://github.com/user-attachments/assets/aedd9b55-f3cc-47c2-94da-f8b7c89133f4" />

<img width="418" height="756" alt="image" src="https://github.com/user-attachments/assets/4848ed89-8241-4e5a-87a0-87202a99fc57" />
