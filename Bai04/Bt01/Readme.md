link bai tap

https://snack.expo.dev/@doanmainhatanh/settingsapp

App	Quản lý trạng thái và điều phối toàn bộ ứng dụng.
SettingCard	Tạo khung giao diện dùng chung cho các nhóm cài đặt.
ProfileSettings	Cho phép nhập họ tên, email và lựa chọn ngôn ngữ.
AppearanceSettings	Thay đổi cỡ chữ và chuyển đổi giao diện sáng/tối.
NotificationSettings	Bật hoặc tắt tùy chọn thông báo.
ActionButton	Tạo nút lưu cài đặt và khôi phục mặc định.
TextInput	Tiếp nhận thông tin cá nhân.
Switch	Chuyển đổi trạng thái bật/tắt.
TouchableOpacity	Xử lý thao tác nhấn nút của người dùng.
AsyncStorage	Lưu trữ cấu hình trên thiết bị, giúp dữ liệu không bị mất khi đóng ứng dụng.
Alert	Hiển thị thông báo và hộp thoại xác nhận đặt lại cấu hình.
useState	Quản lý trạng thái và cập nhật giao diện.
useEffect	Tự động đọc cấu hình đã lưu khi mở ứng dụng.
StyleSheet	Định dạng màu sắc, kích thước và bố cục giao diện.
ScrollView	Cho phép cuộn nội dung trên màn hình điện thoại.

```

import React, { useState, useEffect } from 'react';
import {
  View,
  Text,
  TextInput,
  TouchableOpacity,
  Switch,
  StyleSheet,
  ScrollView,
  Alert,
  StatusBar,
  SafeAreaView,
  ActivityIndicator,
  Platform,
} from 'react-native';

import AsyncStorage from '@react-native-async-storage/async-storage';

const STORAGE_KEY = 'SETTINGS_APP_CONFIG';

const DEFAULT_SETTINGS = {
  fullName: '',
  email: '',
  language: 'vi',
  fontSize: 16,
  darkMode: false,
  notifications: true,
};

const translations = {
  vi: {
    title: 'Cài đặt cá nhân',
    subtitle: 'Cá nhân hóa trải nghiệm của bạn',
    profile: 'THÔNG TIN CÁ NHÂN',
    name: 'Họ và tên',
    namePlaceholder: 'Nhập họ và tên',
    email: 'Địa chỉ email',
    emailPlaceholder: 'Nhập email',
    language: 'Ngôn ngữ',
    appearance: 'GIAO DIỆN',
    font: 'Cỡ chữ',
    small: 'Nhỏ',
    medium: 'Vừa',
    large: 'Lớn',
    preview: 'Đây là nội dung xem trước cỡ chữ.',
    dark: 'Chế độ tối',
    darkDesc: 'Thay đổi giao diện sáng hoặc tối',
    notification: 'THÔNG BÁO',
    notificationTitle: 'Bật thông báo',
    notificationDesc: 'Tùy chọn nhận thông báo',
    save: 'Lưu cài đặt',
    reset: 'Khôi phục mặc định',
    success: 'Thành công',
    saved: 'Đã lưu toàn bộ cài đặt!',
    restored: 'Đã khôi phục cài đặt mặc định!',
    confirm: 'Xác nhận đặt lại',
    confirmMessage: 'Bạn có muốn khôi phục toàn bộ cài đặt mặc định không?',
    cancel: 'Hủy bỏ',
    agree: 'Đồng ý',
    error: 'Thông báo lỗi',
    invalidEmail: 'Email không hợp lệ!',
    storageError: 'Không thể lưu hoặc đọc dữ liệu.',
    guest: 'Người dùng',
    footer: 'Ứng dụng cài đặt cá nhân',
    loading: 'Đang tải cấu hình...',
  },
  en: {
    title: 'Personal Settings',
    subtitle: 'Customize your experience',
    profile: 'PERSONAL INFORMATION',
    name: 'Full name',
    namePlaceholder: 'Enter your full name',
    email: 'Email address',
    emailPlaceholder: 'Enter your email',
    language: 'Language',
    appearance: 'APPEARANCE',
    font: 'Font size',
    small: 'Small',
    medium: 'Medium',
    large: 'Large',
    preview: 'This is a font size preview.',
    dark: 'Dark mode',
    darkDesc: 'Switch between light and dark mode',
    notification: 'NOTIFICATIONS',
    notificationTitle: 'Enable notifications',
    notificationDesc: 'Notification preference',
    save: 'Save settings',
    reset: 'Restore defaults',
    success: 'Success',
    saved: 'All settings have been saved!',
    restored: 'Default settings restored!',
    confirm: 'Confirm reset',
    confirmMessage: 'Do you want to restore all default settings?',
    cancel: 'Cancel',
    agree: 'Confirm',
    error: 'Error',
    invalidEmail: 'Invalid email address!',
    storageError: 'Unable to read or save settings.',
    guest: 'User',
    footer: 'Personal Settings Application',
    loading: 'Loading settings...',
  },
};

function SettingCard({ title, colors, children }) {
  return (
    <View
      style={[
        styles.card,
        {
          backgroundColor: colors.card,
          borderColor: colors.border,
        },
      ]}
    >
      <Text style={[styles.sectionTitle, { color: colors.accent }]}>
        {title}
      </Text>
      {children}
    </View>
  );
}

function ProfileSettings({ settings, update, colors, t }) {
  return (
    <SettingCard title={t.profile} colors={colors}>
      <Text style={[styles.label, {
        color: colors.text,
        fontSize: settings.fontSize,
      }]}>
        {t.name}
      </Text>

      <TextInput
        style={[
          styles.input,
          {
            backgroundColor: colors.input,
            color: colors.text,
            borderColor: colors.border,
            fontSize: settings.fontSize,
          },
        ]}
        placeholder={t.namePlaceholder}
        placeholderTextColor={colors.secondary}
        value={settings.fullName}
        onChangeText={(value) => update('fullName', value)}
      />

      <Text style={[styles.label, {
        color: colors.text,
        fontSize: settings.fontSize,
      }]}>
        {t.email}
      </Text>

      <TextInput
        style={[
          styles.input,
          {
            backgroundColor: colors.input,
            color: colors.text,
            borderColor: colors.border,
            fontSize: settings.fontSize,
          },
        ]}
        placeholder={t.emailPlaceholder}
        placeholderTextColor={colors.secondary}
        value={settings.email}
        keyboardType="email-address"
        autoCapitalize="none"
        onChangeText={(value) => update('email', value)}
      />

      <Text style={[styles.label, {
        color: colors.text,
        fontSize: settings.fontSize,
      }]}>
        {t.language}
      </Text>

      <View style={styles.optionRow}>
        {[
          { value: 'vi', label: '🇻🇳 Tiếng Việt' },
          { value: 'en', label: '🇬🇧 English' },
        ].map((item) => (
          <TouchableOpacity
            key={item.value}
            onPress={() => update('language', item.value)}
            style={[
              styles.option,
              {
                backgroundColor:
                  settings.language === item.value
                    ? colors.accent
                    : colors.input,
                borderColor: colors.border,
              },
            ]}
          >
            <Text style={{
              color: settings.language === item.value
                ? '#FFFFFF'
                : colors.text,
              fontWeight: '700',
            }}>
              {item.label}
            </Text>
          </TouchableOpacity>
        ))}
      </View>
    </SettingCard>
  );
}

function AppearanceSettings({ settings, update, colors, t }) {
  return (
    <SettingCard title={t.appearance} colors={colors}>
      <Text style={[styles.label, {
        color: colors.text,
        fontSize: settings.fontSize,
      }]}>
        {t.font}
      </Text>

      <View style={styles.optionRow}>
        {[
          { value: 14, label: t.small },
          { value: 16, label: t.medium },
          { value: 20, label: t.large },
        ].map((item) => (
          <TouchableOpacity
            key={item.value}
            onPress={() => update('fontSize', item.value)}
            style={[
              styles.option,
              {
                backgroundColor:
                  settings.fontSize === item.value
                    ? colors.accent
                    : colors.input,
                borderColor: colors.border,
              },
            ]}
          >
            <Text style={{
              color: settings.fontSize === item.value
                ? '#FFFFFF'
                : colors.text,
              fontSize: item.value,
              fontWeight: '700',
            }}>
              {item.label}
            </Text>
          </TouchableOpacity>
        ))}
      </View>

      <View style={[
        styles.preview,
        { backgroundColor: colors.input },
      ]}>
        <Text style={{
          color: colors.text,
          fontSize: settings.fontSize,
          textAlign: 'center',
        }}>
          {t.preview}
        </Text>
      </View>

      <View style={styles.switchRow}>
        <Text style={styles.icon}>🌙</Text>

        <View style={styles.switchContent}>
          <Text style={{
            color: colors.text,
            fontSize: settings.fontSize,
            fontWeight: '700',
          }}>
            {t.dark}
          </Text>

          <Text style={{
            color: colors.secondary,
            fontSize: 12,
            marginTop: 5,
          }}>
            {t.darkDesc}
          </Text>
        </View>

        <Switch
          value={settings.darkMode}
          onValueChange={(value) => update('darkMode', value)}
          trackColor={{ false: '#CBD5E1', true: '#A5B4FC' }}
          thumbColor={settings.darkMode ? '#6366F1' : '#FFFFFF'}
        />
      </View>
    </SettingCard>
  );
}

function NotificationSettings({ settings, update, colors, t }) {
  return (
    <SettingCard title={t.notification} colors={colors}>
      <View style={styles.switchRow}>
        <Text style={styles.icon}>🔔</Text>

        <View style={styles.switchContent}>
          <Text style={{
            color: colors.text,
            fontSize: settings.fontSize,
            fontWeight: '700',
          }}>
            {t.notificationTitle}
          </Text>

          <Text style={{
            color: colors.secondary,
            fontSize: 12,
            marginTop: 5,
          }}>
            {t.notificationDesc}
          </Text>
        </View>

        <Switch
          value={settings.notifications}
          onValueChange={(value) => update('notifications', value)}
          trackColor={{ false: '#CBD5E1', true: '#86EFAC' }}
          thumbColor={settings.notifications ? '#16A34A' : '#FFFFFF'}
        />
      </View>
    </SettingCard>
  );
}

function ActionButton({ title, onPress, color, outline }) {
  return (
    <TouchableOpacity
      onPress={onPress}
      activeOpacity={0.8}
      style={[
        styles.button,
        {
          backgroundColor: outline ? 'transparent' : color,
          borderColor: color,
        },
      ]}
    >
      <Text style={[
        styles.buttonText,
        { color: outline ? color : '#FFFFFF' },
      ]}>
        {title}
      </Text>
    </TouchableOpacity>
  );
}

export default function App() {
  const [settings, setSettings] = useState(DEFAULT_SETTINGS);
  const [loading, setLoading] = useState(true);
  const [status, setStatus] = useState('');

  const t = translations[settings.language] || translations.vi;

  const colors = settings.darkMode
    ? {
        background: '#0B1120',
        card: '#172033',
        input: '#222E43',
        text: '#F8FAFC',
        secondary: '#94A3B8',
        border: '#334155',
        accent: '#818CF8',
      }
    : {
        background: '#EEF2FF',
        card: '#FFFFFF',
        input: '#F8FAFC',
        text: '#172033',
        secondary: '#64748B',
        border: '#E2E8F0',
        accent: '#4F46E5',
      };

  useEffect(() => {
    loadSettings();
  }, []);

  function showMessage(title, message) {
    if (Platform.OS === 'web') {
      window.alert(title + '\n' + message);
    } else {
      Alert.alert(title, message);
    }
  }

  async function loadSettings() {
    try {
      const data = await AsyncStorage.getItem(STORAGE_KEY);

      if (data !== null) {
        setSettings({
          ...DEFAULT_SETTINGS,
          ...JSON.parse(data),
        });
      }
    } catch (error) {
      showMessage('Lỗi', 'Không thể đọc cấu hình.');
    } finally {
      setLoading(false);
    }
  }

  function update(key, value) {
    setSettings((previous) => ({
      ...previous,
      [key]: value,
    }));
    setStatus('');
  }

  async function saveSettings() {
    const email = settings.email.trim();
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

    if (email && !emailRegex.test(email)) {
      showMessage(t.error, t.invalidEmail);
      return;
    }

    try {
      await AsyncStorage.setItem(
        STORAGE_KEY,
        JSON.stringify(settings)
      );

      setStatus(t.saved);
      showMessage(t.success, t.saved);
    } catch (error) {
      showMessage(t.error, t.storageError);
    }
  }

  async function resetSettings() {
    try {
      await AsyncStorage.setItem(
        STORAGE_KEY,
        JSON.stringify(DEFAULT_SETTINGS)
      );

      setSettings({ ...DEFAULT_SETTINGS });
      setStatus(translations.vi.restored);

      showMessage(
        translations.vi.success,
        translations.vi.restored
      );
    } catch (error) {
      showMessage(t.error, t.storageError);
    }
  }

  function confirmReset() {
    if (Platform.OS === 'web') {
      if (window.confirm(t.confirmMessage)) {
        resetSettings();
      }
      return;
    }

    Alert.alert(
      t.confirm,
      t.confirmMessage,
      [
        {
          text: t.cancel,
          style: 'cancel',
        },
        {
          text: t.agree,
          style: 'destructive',
          onPress: resetSettings,
        },
      ],
      { cancelable: true }
    );
  }

  if (loading) {
    return (
      <View style={[
        styles.loading,
        { backgroundColor: colors.background },
      ]}>
        <ActivityIndicator size="large" color={colors.accent} />
        <Text style={{ color: colors.text, marginTop: 15 }}>
          {t.loading}
        </Text>
      </View>
    );
  }

  const avatar = settings.fullName.trim()
    ? settings.fullName.trim()
        .split(/\s+/)
        .slice(-2)
        .map((word) => word[0].toUpperCase())
        .join('')
    : '👤';

  return (
    <SafeAreaView style={[
      styles.container,
      { backgroundColor: colors.background },
    ]}>
      <StatusBar
        barStyle={settings.darkMode ? 'light-content' : 'dark-content'}
      />

      <ScrollView
        showsVerticalScrollIndicator={false}
        keyboardShouldPersistTaps="handled"
        contentContainerStyle={styles.scroll}
      >
        <View style={styles.header}>
          <Text style={styles.brand}>⚙ SETTINGS APP</Text>

          <Text style={styles.headerTitle}>
            {t.title}
          </Text>

          <Text style={styles.headerSubtitle}>
            {t.subtitle}
          </Text>

          <View style={styles.profileHeader}>
            <View style={styles.avatar}>
              <Text style={styles.avatarText}>{avatar}</Text>
            </View>

            <View style={{ flex: 1 }}>
              <Text style={styles.profileName}>
                {settings.fullName || t.guest}
              </Text>

              <Text style={styles.profileEmail}>
                {settings.email || 'SettingsApp'}
              </Text>
            </View>

            <Text style={{ fontSize: 25 }}>
              {settings.darkMode ? '🌙' : '☀️'}
            </Text>
          </View>
        </View>

        <ProfileSettings
          settings={settings}
          update={update}
          colors={colors}
          t={t}
        />

        <AppearanceSettings
          settings={settings}
          update={update}
          colors={colors}
          t={t}
        />

        <NotificationSettings
          settings={settings}
          update={update}
          colors={colors}
          t={t}
        />

        {status !== '' && (
          <View style={styles.successBox}>
            <Text style={styles.successText}>
              ✓ {status}
            </Text>
          </View>
        )}

        <ActionButton
          title={'💾  ' + t.save}
          color="#4F46E5"
          onPress={saveSettings}
        />

        <ActionButton
          title={'↻  ' + t.reset}
          color="#EF4444"
          outline
          onPress={confirmReset}
        />

        <Text style={[
          styles.footer,
          { color: colors.secondary },
        ]}>
          SETTINGS APP • VERSION 1.0
        </Text>

        <Text style={[
          styles.footerDescription,
          { color: colors.secondary },
        ]}>
          {t.footer}
        </Text>

        <Text style={[
          styles.footerDescription,
          { color: colors.secondary },
        ]}>
          React Native • Expo • AsyncStorage
        </Text>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    paddingTop: Platform.OS === 'android'
      ? StatusBar.currentHeight
      : 0,
  },
  scroll: {
    padding: 16,
    paddingBottom: 40,
    width: '100%',
    maxWidth: 650,
    alignSelf: 'center',
  },
  header: {
    backgroundColor: '#4338CA',
    borderRadius: 25,
    padding: 22,
    marginBottom: 20,
    elevation: 6,
    shadowColor: '#4338CA',
    shadowOffset: { width: 0, height: 6 },
    shadowOpacity: 0.25,
    shadowRadius: 12,
  },
  brand: {
    color: '#C7D2FE',
    fontSize: 12,
    fontWeight: '800',
    letterSpacing: 2,
  },
  headerTitle: {
    color: '#FFFFFF',
    fontSize: 29,
    fontWeight: '900',
    marginTop: 12,
  },
  headerSubtitle: {
    color: '#E0E7FF',
    fontSize: 13,
    marginTop: 6,
  },
  profileHeader: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: '#FFFFFF20',
    borderRadius: 18,
    padding: 13,
    marginTop: 22,
  },
  avatar: {
    width: 55,
    height: 55,
    borderRadius: 28,
    backgroundColor: '#818CF8',
    alignItems: 'center',
    justifyContent: 'center',
    marginRight: 12,
  },
  avatarText: {
    color: '#FFFFFF',
    fontSize: 22,
    fontWeight: '900',
  },
  profileName: {
    color: '#FFFFFF',
    fontSize: 17,
    fontWeight: '800',
  },
  profileEmail: {
    color: '#E0E7FF',
    fontSize: 12,
    marginTop: 5,
  },
  card: {
    borderRadius: 22,
    padding: 18,
    marginBottom: 16,
    borderWidth: 1,
    elevation: 2,
    shadowColor: '#000000',
    shadowOffset: { width: 0, height: 3 },
    shadowOpacity: 0.05,
    shadowRadius: 6,
  },
  sectionTitle: {
    fontSize: 13,
    fontWeight: '900',
    letterSpacing: 1,
    marginBottom: 18,
  },
  label: {
    fontWeight: '700',
    marginBottom: 9,
  },
  input: {
    borderWidth: 1,
    borderRadius: 13,
    paddingHorizontal: 14,
    paddingVertical: 14,
    marginBottom: 17,
  },
  optionRow: {
    flexDirection: 'row',
    gap: 9,
    marginBottom: 5,
  },
  option: {
    flex: 1,
    borderWidth: 1,
    borderRadius: 12,
    minHeight: 48,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 8,
  },
  preview: {
    padding: 15,
    borderRadius: 12,
    marginTop: 12,
    marginBottom: 18,
  },
  switchRow: {
    flexDirection: 'row',
    alignItems: 'center',
    paddingVertical: 6,
  },
  icon: {
    fontSize: 25,
    marginRight: 12,
  },
  switchContent: {
    flex: 1,
    paddingRight: 8,
  },
  button: {
    padding: 17,
    borderRadius: 15,
    alignItems: 'center',
    justifyContent: 'center',
    borderWidth: 1.5,
    marginBottom: 13,
  },
  buttonText: {
    fontSize: 16,
    fontWeight: '800',
  },
  successBox: {
    backgroundColor: '#DCFCE7',
    borderRadius: 12,
    padding: 14,
    marginBottom: 15,
  },
  successText: {
    color: '#15803D',
    fontWeight: '700',
    textAlign: 'center',
  },
  footer: {
    textAlign: 'center',
    fontSize: 12,
    fontWeight: '800',
    letterSpacing: 1,
    marginTop: 16,
  },
  footerDescription: {
    textAlign: 'center',
    fontSize: 11,
    marginTop: 7,
  },
  loading: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
  },
});

```

ket qua
<img width="422" height="763" alt="image" src="https://github.com/user-attachments/assets/fbfa04cc-ec6f-427c-a9ca-e7366d4a2a5e" />

<img width="418" height="757" alt="image" src="https://github.com/user-attachments/assets/fc16476f-45c4-4ba4-9253-d690963888c6" />

<img width="415" height="758" alt="image" src="https://github.com/user-attachments/assets/5c31ae42-eea7-4c09-b940-88b9d7164e7d" />

<img width="418" height="767" alt="image" src="https://github.com/user-attachments/assets/022c1f29-231e-43ca-ad8d-5bca40fa1735" />

<img width="423" height="747" alt="image" src="https://github.com/user-attachments/assets/09c735c4-c54c-4121-a4c3-20804536f45b" />
