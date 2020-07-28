# JUnitの書き方メモ

***

## Mock化

非StaticメソッドのMock化

```java
@PrepareForTest({ SampleTestClass.class, SampleSpyClass.class })
public class SampleTest {
～

// Mock化
SampleMockClass mock = Mockito.mock(SampleMockClass.class);

// Spy化
SampleSpyClass spy = PowerMockito.spy(new SampleSpyClass());

// Publicメソッド
Mockito.doNothing().when(mock).メソッド名(Mockito.anyString());
Mockito.doReturn(戻り値).when(mock).メソッド名(Mockito.anyString());
Mockito.doThrow(new SampleException()).when(mock).メソッド名(Mockito.anyString());

// Privateメソッド
PowerMockito.doNothing().when(spy, "メソッド名", Mockito.anyString());
PowerMockito.doReturn(戻り値).when(spy, "メソッド名", Mockito.anyString());
PowerMockito.doThrow(new SampleException()).when(spy, "メソッド名", Mockito.anyString());

// newされるインスタンスをMockに変更
PowerMockito.whenNew(SampleMockClass.class).withNoArguments().thenReturn(mock);
PowerMockito.whenNew(SampleSpyClass.class).withAnyArguments().thenReturn(spy);

// Publicメソッドの呼び出し検証
ArgumentCaptor<String> sampleCaptor = ArgumentCaptor.forClass(String.class);
Mockito.verify(mock, Mockito.times(2)).メソッド名(sampleCaptor.capture());
Assert.assertThat(sampleCaptor.getAllValues(), Matchers.contains("1回目の引数", "2回目の引数"));

// Privateメソッドの呼び出し検証
PowerMockito.verifyPrivate(spy, Mockito.times(1)).invoke("メソッド名", Mockito.eq("引数"));

// コンストラクタの検証
PowerMockito.verifyNew(SampleMockClass.class, Mockito.times(1)).withNoArguments();
PowerMockito.verifyNew(SampleSpyClass.class, Mockito.times(1)).withArguments(Mockito.eq("引数"));
```

StaticメソッドのMock化

```java
@PrepareForTest({ SampleTestClass.class, SampleMockClass.class, SampleSpyClass.class })
public class SampleTest {
～

// Mock化
PowerMockito.mockStatic(SampleMockClass.class);

// Spy化
PowerMockito.spy(SampleSpyClass.class);

// Publicメソッド（Mock）
PowerMockito.when(SampleMockClass.メソッド名(Mockito.anyString())).thenReturn(戻り値);

// Publicメソッド（Spy）
PowerMockito.doReturn(戻り値).when(SampleSpyClass.class);
SampleSpyClass.メソッド名(Mockito.anyString());

// Privateメソッド（引数なし）
PowerMockito.when(SampleSpyClass.class, "メソッド名").thenReturn(戻り値);

// Privateメソッド（引数あり）
PowerMockito.doReturn(戻り値).when(SampleSpyClass.class, "メソッド名", Mockito.anyString());

// Publicメソッドの呼び出し検証
ArgumentCaptor<String> sampleCaptor = ArgumentCaptor.forClass(String.class);
PowerMockito.verifyStatic(SampleMockClass.class, Mockito.times(2));
SampleMockClass.メソッド名(sampleCaptor.capture());
Assert.assertThat(sampleCaptor.getAllValues(), Matchers.contains("1回目の引数", "2回目の引数"));

// Privateメソッドの呼び出し検証
PowerMockito.verifyPrivate(SampleSpyClass.class, Mockito.times(1)).invoke("メソッド名", Mockito.eq("引数"));
```

## Matcher

値の比較

```java
// 同じ値であること
Assert.assertThat("value", Matchers.is("value"));

// nullであること
Assert.assertThat(null, Matchers.nullValue());

// nullでないこと
Assert.assertThat("", Matchers.notNullValue());

// 指定したクラスのインスタンスであること
Assert.assertThat("string", Matchers.instanceOf(String.class));

// 指定した文字列で始まること
Assert.assertThat("string", Matchers.startsWith("st"));

// 指定した文字列で終わること
Assert.assertThat("string", Matchers.endsWith("ng"));

// 指定した文字列が含まれること
Assert.assertThat("string", Matchers.containsString("ri"));

// 指定した順序で文字列が現れること
Assert.assertThat("string", Matchers.stringContainsInOrder(Arrays.asList("st", "ri", "ng")));

// 大文字・小文字を区別せずに比較
Assert.assertThat("string", Matchers.equalToIgnoringCase("STRING"));

// 指定した範囲の値であること
Assert.assertThat(0.5, Matchers.closeTo(0.5, 0.6));
```

リストの比較

```java
List<String> actual = Arrays.asList("a", "b", "c");

// 指定したサイズであること
Assert.assertThat(actual, Matchers.hasSize(3));

// 指定した要素を持つこと
Assert.assertThat(actual, Matchers.hasItem("a"));

// 指定した要素を全て含むこと
Assert.assertThat(actual, Matchers.hasItems("a", "b"));

// 全ての要素が等しいこと
Assert.assertThat(actual, Matchers.contains("a", "b", "c"));

// 順序を無視して全ての要素が含まれること
Assert.assertThat(actual, Matchers.containsInAnyOrder("c", "b", "a"));
```

Mapの比較

```java
Map<String, String> actual = new HashMap<>();
actual.put("1", "a");
actual.put("2", "b");
actual.put("3", "c");

// 指定したキーを持つこと
Assert.assertThat(actual, Matchers.hasKey("1"));

// 指定した値を持つこと
Assert.assertThat(actual, Matchers.hasValue("b"));

// 指定したエントリを持つこと
Assert.assertThat(actual, Matchers.hasEntry("3", "c"));
```

Matcherの組み合わせ

```java
// 否定する
Assert.assertThat("string", Matchers.not(Matchers.containsString("xx")));

// AND条件で結合する
Assert.assertThat("string", Matchers.allOf(Matchers.startsWith("st"), Matchers.endsWith("ng")));

// OR条件で結合する
Assert.assertThat("string", Matchers.anyOf(Matchers.containsString("ri"), Matchers.containsString("xx")));
```
