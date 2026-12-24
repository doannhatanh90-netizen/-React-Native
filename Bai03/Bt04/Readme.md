link bai tap

App.js

Quản lý giao diện chính, trạng thái hồ sơ, kiểm tra dữ liệu và xử lý các chức năng lưu, cập nhật, xóa hồ sơ.

```
import React, { useState, useEffect } from 'react';

import {
  View,
  Text,
  StyleSheet,
  ScrollView,
  TouchableOpacity,
  Alert,
  SafeAreaView,
  KeyboardAvoidingView,
  Platform,
  ActivityIndicator,
  StatusBar,
} from 'react-native';

import ProfileInput from './components/ProfileInput';
import ProfileCard from './components/ProfileCard';

import {
  saveProfile,
  getProfile,
  deleteProfile,
} from './services/storage';

const EMPTY_PROFILE = {
  code: '',
  fullname: '',
  className: '',
  email: '',
  hobby: '',
};

export default function App() {
  const [form, setForm] = useState({
    ...EMPTY_PROFILE,
  });

  const [profile, setProfile] = useState(null);
  const [errors, setErrors] = useState({});
  const [loading, setLoading] = useState(true);
  const [busy, setBusy] = useState(false);

  useEffect(() => {
    loadProfile();
  }, []);

  const loadProfile = async () => {
    try {
      const data = await getProfile();

      if (data) {
        setProfile(data);
        setForm(data);
      }
    } catch (error) {
      Alert.alert(
        'Lỗi',
        'Không thể đọc hồ sơ đã lưu.'
      );
    } finally {
      setLoading(false);
    }
  };

  const handleChange = (key, value) => {
    setForm(previous => ({
      ...previous,
      [key]: value,
    }));

    setErrors(previous => ({
      ...previous,
      [key]: '',
    }));
  };

  const validate = () => {
    const newErrors = {};

    if (!form.code.trim()) {
      newErrors.code = 'Vui lòng nhập mã sinh viên.';
    }

    if (!form.fullname.trim()) {
      newErrors.fullname = 'Vui lòng nhập họ tên.';
    }

    if (!form.className.trim()) {
      newErrors.className = 'Vui lòng nhập lớp.';
    }

    if (!form.email.trim()) {
      newErrors.email = 'Vui lòng nhập email.';
    } else if (
      !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(
        form.email.trim()
      )
    ) {
      newErrors.email = 'Email không hợp lệ.';
    }

    if (!form.hobby.trim()) {
      newErrors.hobby = 'Vui lòng nhập sở thích.';
    }

    setErrors(newErrors);

    return Object.keys(newErrors).length === 0;
  };

  const handleSave = async () => {
    if (busy || !validate()) return;

    setBusy(true);

    try {
      const data = {
        code: form.code.trim(),
        fullname: form.fullname.trim(),
        className: form.className.trim(),
        email: form.email.trim(),
        hobby: form.hobby.trim(),
      };

      await saveProfile(data);

      const message = profile
        ? 'Cập nhật hồ sơ thành công!'
        : 'Lưu hồ sơ thành công!';

      setProfile(data);
      setForm(data);

      Alert.alert('Thành công', message);
    } catch (error) {
      Alert.alert(
        'Lỗi',
        'Không thể lưu hồ sơ.'
      );
    } finally {
      setBusy(false);
    }
  };

  const handleDelete = () => {
    if (busy) return;

    if (!profile) {
      Alert.alert(
        'Thông báo',
        'Chưa có hồ sơ để xóa.'
      );
      return;
    }

    Alert.alert(
      'Xác nhận xóa',
      'Bạn có chắc chắn muốn xóa hồ sơ sinh viên?',
      [
        {
          text: 'Hủy bỏ',
          style: 'cancel',
        },
        {
          text: 'Đồng ý',
          style: 'destructive',
          onPress: async () => {
            setBusy(true);

            try {
              await deleteProfile();

              setProfile(null);
              setForm({ ...EMPTY_PROFILE });
              setErrors({});

              Alert.alert(
                'Thành công',
                'Đã xóa hồ sơ sinh viên!'
              );
            } catch (error) {
              Alert.alert(
                'Lỗi',
                'Không thể xóa hồ sơ.'
              );
            } finally {
              setBusy(false);
            }
          },
        },
      ]
    );
  };

  if (loading) {
    return (
      <View style={styles.loading}>
        <ActivityIndicator
          size="large"
          color="#4F46E5"
        />
        <Text style={styles.loadingText}>
          Đang tải hồ sơ...
        </Text>
      </View>
    );
  }

  return (
    <SafeAreaView style={styles.safeArea}>
      <StatusBar
        barStyle="dark-content"
        backgroundColor="#EEF2FF"
      />

      <KeyboardAvoidingView
        style={{ flex: 1 }}
        behavior={
          Platform.OS === 'ios'
            ? 'padding'
            : undefined
        }
      >
        <ScrollView
          keyboardShouldPersistTaps="handled"
          contentContainerStyle={styles.content}
          showsVerticalScrollIndicator={false}
        >
          <View style={styles.header}>
            <Text style={styles.badge}>
              REACT NATIVE • BT04
            </Text>

            <View style={styles.logo}>
              <Text style={styles.logoText}>SV</Text>
            </View>

            <Text style={styles.title}>
              PROFILE APP
            </Text>

            <Text style={styles.subtitle}>
              Quản lý hồ sơ sinh viên
            </Text>

            <Text style={styles.description}>
              Lưu trữ thông tin cá nhân ngay trên
              thiết bị của bạn.
            </Text>
          </View>

          <View style={styles.formCard}>
            <Text style={styles.formTitle}>
              {profile
                ? 'Cập nhật hồ sơ'
                : 'Tạo hồ sơ sinh viên'}
            </Text>

            <Text style={styles.formSubtitle}>
              Vui lòng nhập đầy đủ thông tin bên dưới.
            </Text>

            <ProfileInput
              label="Mã sinh viên"
              value={form.code}
              placeholder="VD: CDCNTT18A01"
              onChangeText={value =>
                handleChange('code', value)
              }
              error={errors.code}
            />

            <ProfileInput
              label="Họ và tên"
              value={form.fullname}
              placeholder="Nhập họ và tên"
              onChangeText={value =>
                handleChange('fullname', value)
              }
              error={errors.fullname}
            />

            <ProfileInput
              label="Lớp"
              value={form.className}
              placeholder="VD: CDCNTT18A"
              onChangeText={value =>
                handleChange('className', value)
              }
              error={errors.className}
            />

            <ProfileInput
              label="Email"
              value={form.email}
              placeholder="sinhvien@example.com"
              keyboardType="email-address"
              onChangeText={value =>
                handleChange('email', value)
              }
              error={errors.email}
            />

            <ProfileInput
              label="Sở thích"
              value={form.hobby}
              placeholder="Nhập sở thích của bạn"
              multiline
              onChangeText={value =>
                handleChange('hobby', value)
              }
              error={errors.hobby}
            />

            <TouchableOpacity
              style={[
                styles.saveButton,
                busy && styles.disabled,
              ]}
              onPress={handleSave}
              disabled={busy}
              activeOpacity={0.8}
            >
              <Text style={styles.saveText}>
                {busy
                  ? 'Đang xử lý...'
                  : profile
                  ? 'CẬP NHẬT HỒ SƠ'
                  : 'LƯU THÔNG TIN'}
              </Text>
            </TouchableOpacity>

            <TouchableOpacity
              style={[
                styles.deleteButton,
                busy && styles.disabled,
              ]}
              onPress={handleDelete}
              disabled={busy}
              activeOpacity={0.8}
            >
              <Text style={styles.deleteText}>
                XÓA HỒ SƠ
              </Text>
            </TouchableOpacity>
          </View>

          {profile ? (
            <ProfileCard profile={profile} />
          ) : (
            <View style={styles.emptyCard}>
              <Text style={styles.emptyTitle}>
                Chưa có hồ sơ
              </Text>
              <Text style={styles.emptyText}>
                Thông tin sinh viên sẽ hiển thị
                tại đây sau khi lưu.
              </Text>
            </View>
          )}

          <Text style={styles.footer}>
            PROFILE APP • ASYNCSTORAGE
          </Text>

          <Text style={styles.footer}>
            Bài 03 - Bài tập 04
          </Text>
        </ScrollView>
      </KeyboardAvoidingView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  safeArea: {
    flex: 1,
    backgroundColor: '#EEF2FF',
  },
  content: {
    padding: 18,
    paddingTop: Platform.OS === 'android' ? 40 : 15,
    paddingBottom: 35,
  },
  header: {
    backgroundColor: '#3730A3',
    borderRadius: 25,
    padding: 25,
    alignItems: 'center',
    marginBottom: 20,
    elevation: 5,
  },
  badge: {
    backgroundColor: '#6366F1',
    color: '#FFFFFF',
    fontSize: 11,
    fontWeight: 'bold',
    paddingHorizontal: 14,
    paddingVertical: 7,
    borderRadius: 20,
    marginBottom: 18,
  },
  logo: {
    width: 76,
    height: 76,
    borderRadius: 38,
    backgroundColor: '#FFFFFF',
    justifyContent: 'center',
    alignItems: 'center',
    marginBottom: 15,
  },
  logoText: {
    color: '#4338CA',
    fontSize: 30,
    fontWeight: 'bold',
  },
  title: {
    color: '#FFFFFF',
    fontSize: 30,
    fontWeight: '900',
    letterSpacing: 2,
  },
  subtitle: {
    color: '#E0E7FF',
    fontSize: 18,
    fontWeight: '600',
    marginTop: 7,
  },
  description: {
    color: '#C7D2FE',
    fontSize: 13,
    textAlign: 'center',
    marginTop: 10,
    lineHeight: 20,
  },
  formCard: {
    backgroundColor: '#FFFFFF',
    padding: 20,
    borderRadius: 22,
    elevation: 4,
  },
  formTitle: {
    color: '#1E1B4B',
    fontSize: 23,
    fontWeight: 'bold',
  },
  formSubtitle: {
    color: '#64748B',
    fontSize: 14,
    marginTop: 7,
    marginBottom: 22,
  },
  saveButton: {
    backgroundColor: '#4F46E5',
    padding: 17,
    borderRadius: 13,
    alignItems: 'center',
    marginTop: 5,
  },
  saveText: {
    color: '#FFFFFF',
    fontWeight: 'bold',
    fontSize: 16,
  },
  deleteButton: {
    backgroundColor: '#FFF1F2',
    borderWidth: 1,
    borderColor: '#FDA4AF',
    padding: 16,
    borderRadius: 13,
    alignItems: 'center',
    marginTop: 12,
  },
  deleteText: {
    color: '#DC2626',
    fontSize: 16,
    fontWeight: 'bold',
  },
  disabled: {
    opacity: 0.5,
  },
  emptyCard: {
    backgroundColor: '#E0E7FF',
    borderRadius: 18,
    padding: 22,
    marginTop: 20,
    alignItems: 'center',
  },
  emptyTitle: {
    color: '#3730A3',
    fontWeight: 'bold',
    fontSize: 18,
  },
  emptyText: {
    color: '#6366F1',
    fontSize: 14,
    textAlign: 'center',
    marginTop: 8,
  },
  footer: {
    textAlign: 'center',
    color: '#64748B',
    fontSize: 12,
    marginTop: 10,
  },
  loading: {
    flex: 1,
    backgroundColor: '#EEF2FF',
    justifyContent: 'center',
    alignItems: 'center',
  },
  loadingText: {
    marginTop: 15,
    color: '#4338CA',
  },
});
```

ProfileInput.js

Xây dựng ô nhập liệu có thể tái sử dụng, hiển thị tiêu đề và thông báo lỗi khi dữ liệu không hợp lệ.

```
import React from 'react';
import {
  View,
  Text,
  TextInput,
  StyleSheet,
} from 'react-native';

export default function ProfileInput({
  label,
  value,
  onChangeText,
  placeholder,
  keyboardType = 'default',
  multiline = false,
  error,
}) {
  return (
    <View style={styles.container}>
      <Text style={styles.label}>
        {label} <Text style={styles.required}>*</Text>
      </Text>

      <TextInput
        style={[
          styles.input,
          multiline && styles.multiline,
          error && styles.errorInput,
        ]}
        value={value}
        onChangeText={onChangeText}
        placeholder={placeholder}
        placeholderTextColor="#94A3B8"
        keyboardType={keyboardType}
        multiline={multiline}
        autoCapitalize={
          keyboardType === 'email-address'
            ? 'none'
            : 'sentences'
        }
        autoCorrect={false}
      />

      {!!error && (
        <Text style={styles.error}>{error}</Text>
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    marginBottom: 16,
  },
  label: {
    fontSize: 15,
    fontWeight: '700',
    color: '#334155',
    marginBottom: 8,
  },
  required: {
    color: '#EF4444',
  },
  input: {
    backgroundColor: '#F8FAFC',
    borderWidth: 1,
    borderColor: '#CBD5E1',
    borderRadius: 13,
    paddingHorizontal: 15,
    paddingVertical: 14,
    fontSize: 16,
    color: '#0F172A',
  },
  multiline: {
    minHeight: 85,
    textAlignVertical: 'top',
  },
  errorInput: {
    borderColor: '#EF4444',
    backgroundColor: '#FFF1F2',
  },
  error: {
    color: '#DC2626',
    fontSize: 13,
    marginTop: 5,
  },
});
```

ProfileCard.js

Hiển thị thông tin sinh viên đã lưu, bao gồm ảnh đại diện dạng chữ viết tắt, mã sinh viên, họ tên, lớp, email và sở thích.

```
import React from 'react';
import {
  View,
  Text,
  StyleSheet,
} from 'react-native';

export default function ProfileCard({ profile }) {
  if (!profile) return null;

  const items = [
    ['Mã sinh viên', profile.code],
    ['Họ và tên', profile.fullname],
    ['Lớp', profile.className],
    ['Email', profile.email],
    ['Sở thích', profile.hobby],
  ];

  return (
    <View style={styles.card}>
      <View style={styles.avatar}>
        <Text style={styles.avatarText}>
          {profile.fullname
            .trim()
            .split(/\s+/)
            .slice(-2)
            .map(word => word[0].toUpperCase())
            .join('')}
        </Text>
      </View>

      <Text style={styles.name}>
        {profile.fullname}
      </Text>

      <Text style={styles.status}>
        ✓ Hồ sơ đã được lưu
      </Text>

      {items.map(([label, value]) => (
        <View style={styles.row} key={label}>
          <Text style={styles.label}>{label}</Text>
          <Text style={styles.value}>{value}</Text>
        </View>
      ))}
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: '#FFFFFF',
    borderRadius: 22,
    padding: 22,
    marginTop: 20,
    borderWidth: 1,
    borderColor: '#C7D2FE',
    elevation: 4,
  },
  avatar: {
    width: 76,
    height: 76,
    borderRadius: 38,
    backgroundColor: '#4F46E5',
    alignItems: 'center',
    justifyContent: 'center',
    alignSelf: 'center',
  },
  avatarText: {
    fontSize: 28,
    fontWeight: 'bold',
    color: '#FFFFFF',
  },
  name: {
    fontSize: 23,
    fontWeight: 'bold',
    color: '#1E1B4B',
    textAlign: 'center',
    marginTop: 12,
  },
  status: {
    color: '#059669',
    fontWeight: '600',
    textAlign: 'center',
    marginVertical: 12,
  },
  row: {
    paddingVertical: 12,
    borderBottomWidth: 1,
    borderBottomColor: '#E2E8F0',
  },
  label: {
    color: '#64748B',
    fontSize: 13,
    marginBottom: 5,
  },
  value: {
    color: '#1E293B',
    fontSize: 17,
    fontWeight: '600',
  },
});
```

storage.js

Quản lý các thao tác lưu, đọc, cập nhật và xóa dữ liệu bằng AsyncStorage.

```
import AsyncStorage from '@react-native-async-storage/async-storage';

const STORAGE_KEY = '@student_profile';

export const saveProfile = async (profile) => {
  await AsyncStorage.setItem(
    STORAGE_KEY,
    JSON.stringify(profile)
  );
};

export const getProfile = async () => {
  const data = await AsyncStorage.getItem(STORAGE_KEY);
  return data ? JSON.parse(data) : null;
};

export const deleteProfile = async () => {
  await AsyncStorage.removeItem(STORAGE_KEY);
};
```

package.json

Khai báo các thư viện cần thiết cho ứng dụng.

```
{
  "dependencies": {
    "@react-native-async-storage/async-storage": "2.2.0"
  }
}
```

ket qua

<img width="418" height="753" alt="image" src="https://github.com/user-attachments/assets/a1b03584-703c-4bc4-b74d-d95025806df3" />

<img width="417" height="750" alt="image" src="https://github.com/user-attachments/assets/15625297-04dd-44b5-a616-0b72ee99f9ee" />
