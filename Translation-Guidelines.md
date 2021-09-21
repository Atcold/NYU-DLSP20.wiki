Thank you for your interest about contributing translation.

Here is your guideline & tips for contribution.

1. [Preserve original content](#preserve-original-content)
2. [Language Code](#language-code)
3. [Automated translation](#automated-translation)


# Preserve original content

While translating, keep the original content in English being translated as commented text:

![original-content-commented.png](https://i.imgur.com/WPHpVu5.png)

Use 

    <!-- 
    -->

before each block of text, titles, and captions below images.

This helps to keep track of which version has been translated, and makes much easier the reviewing process.

# Language Code

Please add `[your language code]` before your title of PR. Like below.

`[KR] Translation of 02`

Also we should classify our PR like _translation_, _fix_ , etc.

# Automated translation

[This notebook](https://colab.research.google.com/drive/1yJmBapKDtO6K9SSh4I06VObj1amnbilT) allows you to generate an automated translation of the MD source file in whatever language respecting the format described above.