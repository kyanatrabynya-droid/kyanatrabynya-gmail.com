
# math_lab_set_count.py

# دریافت ورودی از کاربر
items = input("اعضای مجموعه را با فاصله وارد کن: ")

# جدا کردن اعضا با استفاده از فاصله
elements = items.split()

# ساخت مجموعه (برای حذف تکراری‌ها)
unique_elements = set(elements)

# شمارش اعضای یکتا
count = len(unique_elements)

print("تعداد اعضای مجموعه:", count)
