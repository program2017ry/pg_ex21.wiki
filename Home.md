====
step毎にパッケージを作り、そこに前のstepのプログラムをコピーしてから、修正をしてください。
■step1：プロジェクト内に「step1」というパッケージを作成し、現在のプログラムをそこにコピーしてください。

■step2：メソッドを導入する
◇case1、case2、case5、case9の処理をそれぞれメソッドにして下さい

■step3：Recordクラスを導入する
◇こちらのRecordクラスを、このプロジェクトにコピーしてください。
https://github.com/amapyon/pg_ex23_sample/tree/master/src/step0

◇コピーしたRecordクラスの動作を確認するために、RecordTestクラスを作成してください。

テストコードのイメージです。
Record record = new Record("2 C1 090-1234-0002");
assertEquals("C1", record.getServiceCode());

全てのメソッドに対してテストコードを作成してください。

◇CalcTelephoneBillクラスを、Recordクラスを使うように修正してください。

今後は、以下を予定しています。

■step4：RecordReaderクラスを導入する
◇こちらのRecordReaderクラスを、このプロジェクトにコピーしてください。
https://github.com/amapyon/pg_ex23_sample/tree/master/src/step0

◇コピーしたRecordクラスの動作を確認するために、RecordReaderTestクラスを作成してください。
◇CalcTelephoneBillクラスをRecordReaderクラスを使うように修正してください。

■step5：Inoviceクラスを導入する
◇1件の請求書データを保持するInvoiceクラスを作ってください。

◇保持するデータは以下です。
・契約者電話番号(初期値はnull)
・基本料金(初期値は0)
・通話料金(初期値は0)

◇Invoiceクラスの仕様は、InvoiceTestクラスの通りとします
https://gist.github.com/amapyon/a1e8118fafad0376143081edb3672a7b

◇CalcTelephoneBillクラスを、Invoiceクラスを使うように修正してください。


■step6：InvoiceWriterクラスを導入する
◇1件の請求書データ(Invoiceクラスのインスタンス)を受け取って、
　その内容を出力するInvoiceWriterクラスを作ってください

◇InvoiceWriterクラスの仕様は、InvoiceWriterTestクラスの通りとします
https://gist.github.com/amapyon/0667151a33d6492cf53773ed9ea30db5

◇CalcTelephoneBillクラスを、InvoiceWriterクラスを使うように修正してください。


■step7：DayServiceクラスを導入する
◇昼トク割引の情報を管理するDayServiceクラスを作成してください。
　DayServiceクラスの仕様は、DayServiceTestクラスの通りとします。
https://gist.github.com/amapyon/3d4a8268c30fa0d02e9059feb3a5f88f

◇CalcTelephoneBillクラスを、DayServiceクラスを使うように修正してください。


■step8：FamilyServiceクラスを導入する
◇家族割引の情報を管理するFamilyServiceクラスを作成してください。
　FamilyServiceクラスの仕様は、FamilyServiceTestクラスの通りとします。
https://gist.github.com/amapyon/08d9cc078a2e94815c63614e8342a025

◇CalcTelephoneBillクラスを、FamilyServiceクラスを使うように修正してください。


■step9：Serviceインタフェースを導入する
◇昼トク割引と家族割引の共通のメソッドをServiceインタフェースとして切り出してください。
public interface Service {
   // 変数を初期化する
   void clear();

   // 割引サービスに加入しているかを検査する
   void checkService(Record record);

   // 単価を計算する
   int calcUnitPrice(Record record, int unitPrice);

   // 基本料金を計算する
   int calcBasicCharge(int basicCharge);
}

◇昼トク割引と家族割引にServiceインタフェースを実装(implements)してください。

■step10：ServiceCollectionクラスを導入する
◇割引サービスを取りまとめるServiceCollectionクラスを作成してください。
　ServiceCollectionクラスの仕様は、ServiceCollectionTestクラスの通りとします。
https://gist.github.com/amapyon/6f77ea97bcb587c8cba1165fe3ff9f3f

◇CalcTelephoneBillクラスを、ServiceCollectionクラスを使うように修正してください。

⇒これ以降、課題#23相当になります。


■step11：TimeService抽象クラス、NightServiceクラスを導入する
◇DayServiceクラスとNightServiceクラスの共通部分を、TimeService抽象クラスとしてください

◇DayServiceクラスを、NightServiceクラスを継承するように変更してください
　変更しても以前のテストケースを修正せずに動作することを確認してください。

◇夜トク割引サービスを管理するNightServiceクラスを作成してください。
　NightServiceクラスは、TimeServiceクラスを継承するようにしてください
・サービスコード：E3
・割引対象時間：23:00-3:59
・基本料金：500円増
・通話単価割引：5円/分

◇NightServiceTestクラスを作成してください

◇ServiceCollectionクラスを、NightServiceクラスを使うように修正してください。

◇ServiceCollectionTestクラスを、夜トク割引に対応しているかを確認できるようにしてください。


■step12：MorningServiceクラスを導入する
◇朝トク割引サービスを管理するMoriningServiceクラスを導入してください。
　MorningServiceクラスは、TimeServiceクラスを継承してください
・サービスコード：E3
・割引対象時間：6:00-7:59
・基本料金：200円増
・通話単価割引：10円/分

◇MoriningServiceTestクラスを作成してください

◇配布したUMLで記述された設計書のクラス図に、MorningServiceクラスを追加してください
　⇒クラス図も提出してください

◇ServiceCollectionクラスを、MorningServiceクラスを使うように修正してください。

◇ServiceCollectionTestクラスを、朝トク割引に対応しているかを確認できるようにしてください。
==== 
