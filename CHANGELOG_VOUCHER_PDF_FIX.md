# Payment Voucher PDF 500 பிழை திருத்தம் (app.py: build_payment_voucher_pdf)
- காரணம்: இதழ் பெயரில் "–" (en dash) போன்ற Latin-1 அல்லாத குறி (எ.கா. "VOICE&DATA (Part 1 · Jul–Aug)") இருந்தால் Times/Helvetica (core font) ஏற்காமல் PDF உருவாக்கம் உடைந்து 500 வந்தது.
- திருத்தம்: – — ‘ ’ “ ” … ₹ போன்றவற்றை பாதுகாப்பான குறிகளாக மாற்றும்; மற்றவை '?'. தமிழ் எழுத்துகள் மாறாது.
