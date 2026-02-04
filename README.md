# Postgres-SQL-Trigger-
Trigger
Triggerlar PostgreSQL da jadvlada ma'lum bir hodisa (event) sodir bo'lganda avtomatik ravishda 
chaqiriladigan funksiyalardir. Ular quyidagi holatlarda ishlatiladi:
Ma'lumotlar yaxlitligini taminlash: Masalan, ma'lum bir ustundagi qiymatlarning to'g'riligi tekshirish.
Loglash :O'zgartirishlar tarixini saqlash.
Avtomotlashtirish: Masalan ,yangi yozuv qo'shilganda boshqa jadvalni yangilash.
Qoidalar qo'llash :Masalan ,foydalanuvchi ma'lumotlarni yangilashda qo'shimcha tekshiruvlar
o'tkazish.
Triger funskiyasi sintaksisi
create or replace function trigger_function_name()
returns trigger as $$
begin
--Trigger logikasi
return new:-yoki return old;yoki null;
end;
$$ language plpsql;
RETURNS TRIGGER:Funksiya trigger sifatida ishlatilish uchun maxsus tur.
NEW :insert yoki update operatsiyalarda yangi qator ma'lumotlari.
OLD:UPDATE yoki DELETE operatsiyalarni eski qator malumotlari.
RETURN:Trigger funksiyasi NEW ,OLD yoki NULL qaytarishi kerak.NULL qaytarsa ,operatsiya bekor qilinadi.
Trigger yaratish sintaksisi 
CREATE [OR REPLACE]TRIGGER trigger_name
{BEFORE |AFTER |INSTEAD OF}{INSERT|UPDATE[OF column_name[,..]]|DELETE|TRUNCATE}
ON table_name
[for each{ROW|STATEMENT}]
[WHEN(condition)]
EXECUTE FUNCTION trigger_function_name();
trigger_name: Trigger nomi.
BEFORE:Operatsiyadan olldin ishlaydi (masalan, ma'lumotlarni tekshirish yoki o'zgartirish uchun).
AFTER:Operatsiyadan keyin ishlaydi (masalan, loglash yoki boshqa jadvallarni yangilash uchun).
INSTEAD OF:View jadvallarda ishlatiladi, operatsiyani o'zgartirish uchun.
INSERT|UPDATE|DELETE|TRUNCATE:Trigger qaysi operatsiyaga javob berishini belgilaydi.
OF column_name: Faqat muayyan ustunlar yangilanganda triggerni ishga tushiradi (UPDATE uchun).
FOR EACH ROW: Har bir qator uchun alohida ishlaydi.
FOR EACH STATEMENT:Butun operatsiya uchun bir marta ishlaydi.
WHEN(condition): Trigger faqat shart bajarilguncha ishga tushdai.
EXECUTE FUNCTION:Chaqiriladigan trigger funksiyani.
Trigger fuksiyalarda maxsus o'zgaruvchilar.
NEW INSERT yoki UPDATE da yangi qator ma'lumotlari(row-level triggerlarda).
OLD :UPDATE YOKI DELETE  da eski qator ma'lumotlari (row-level triggerlarda).
TG_OP:Operatsiya turi(INSERT ,UPDATE,DELETE ,TRUCATE).
TG_TABLE_NAME:Triger ishlayotgan jadval nomi.
TG_WHEN:Trigger qachon ishga tushgani (BEFORE,AFTER,INSTEAD OF).
TG_LEVEL:Trigger turi(ROW yoki STATEMENT).
TG_ARGV:Trigger uzatilgan qo'shimcha argumentlar(CREATE TRIGGER da ko'rsatilgan).
