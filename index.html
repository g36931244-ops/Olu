
from reportlab.lib.pagesizes import A4
from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle
from reportlab.lib.units import cm
from reportlab.lib import colors
from reportlab.platypus import (SimpleDocTemplate, Paragraph, Spacer, Table,
                                 TableStyle, HRFlowable)
from reportlab.lib.enums import TA_CENTER, TA_JUSTIFY, TA_LEFT

OUTPUT = "/mnt/user-data/outputs/relazione_fisica.pdf"

doc = SimpleDocTemplate(
    OUTPUT,
    pagesize=A4,
    rightMargin=2.5*cm,
    leftMargin=2.5*cm,
    topMargin=2.5*cm,
    bottomMargin=2.5*cm,
)

styles = getSampleStyleSheet()

# Custom styles
title_style = ParagraphStyle(
    'CustomTitle',
    parent=styles['Title'],
    fontSize=18,
    textColor=colors.HexColor('#1a237e'),
    spaceAfter=6,
    alignment=TA_CENTER,
)
subtitle_style = ParagraphStyle(
    'Subtitle',
    parent=styles['Normal'],
    fontSize=11,
    textColor=colors.HexColor('#3949ab'),
    alignment=TA_CENTER,
    spaceAfter=4,
)
heading1 = ParagraphStyle(
    'H1',
    parent=styles['Heading1'],
    fontSize=13,
    textColor=colors.HexColor('#1a237e'),
    spaceBefore=14,
    spaceAfter=6,
    borderPad=2,
)
heading2 = ParagraphStyle(
    'H2',
    parent=styles['Heading2'],
    fontSize=11,
    textColor=colors.HexColor('#283593'),
    spaceBefore=10,
    spaceAfter=4,
)
body = ParagraphStyle(
    'Body',
    parent=styles['Normal'],
    fontSize=10.5,
    leading=15,
    alignment=TA_JUSTIFY,
    spaceAfter=6,
)
formula_style = ParagraphStyle(
    'Formula',
    parent=styles['Normal'],
    fontSize=11,
    alignment=TA_CENTER,
    spaceBefore=6,
    spaceAfter=6,
    textColor=colors.HexColor('#1b5e20'),
)

story = []

# ── INTESTAZIONE ──
story.append(Paragraph("RELAZIONE DI LABORATORIO DI FISICA", title_style))
story.append(Paragraph("Verifica della proporzionalità diretta tra massa e forza peso", subtitle_style))
story.append(Paragraph("Determinazione sperimentale dell'accelerazione di gravità <i>g</i>", subtitle_style))
story.append(Spacer(1, 4))
story.append(HRFlowable(width="100%", thickness=2, color=colors.HexColor('#1a237e')))
story.append(Spacer(1, 10))

# Info tabella
info_data = [
    ["Materia:", "Fisica", "Data:", "27/04/2026"],
    ["Classe:", "Liceo / ITI", "Gruppo:", "–"],
]
info_table = Table(info_data, colWidths=[3*cm, 6*cm, 3*cm, 5*cm])
info_table.setStyle(TableStyle([
    ('FONTSIZE', (0,0), (-1,-1), 10),
    ('FONTNAME', (0,0), (0,-1), 'Helvetica-Bold'),
    ('FONTNAME', (2,0), (2,-1), 'Helvetica-Bold'),
    ('TEXTCOLOR', (0,0), (-1,-1), colors.HexColor('#1a237e')),
    ('BOTTOMPADDING', (0,0), (-1,-1), 4),
]))
story.append(info_table)
story.append(Spacer(1, 12))

# ── 1. OBIETTIVO ──
story.append(Paragraph("1. Obiettivo dell'esperimento", heading1))
story.append(Paragraph(
    "L'esperimento si propone di verificare sperimentalmente la relazione di proporzionalità "
    "diretta tra la <b>massa</b> <i>m</i> di un corpo e la corrispondente <b>forza peso</b> <i>F<sub>p</sub></i>, "
    "e di ricavare il valore della costante di proporzionalità, identificabile con "
    "l'accelerazione di gravità terrestre <i>g</i>.",
    body
))

# ── 2. PREREQUISITI TEORICI ──
story.append(Paragraph("2. Prerequisiti teorici", heading1))
story.append(Paragraph(
    "Prima di svolgere l'esperimento è necessario conoscere:",
    body
))
prereq_items = [
    "• Gli strumenti di misura e le loro caratteristiche (portata, sensibilità, errore di lettura).",
    "• La differenza tra <b>massa</b> e <b>forza peso</b>: la massa è una proprietà intrinseca del corpo "
      "(si misura in kg), mentre la forza peso è la forza gravitazionale che agisce su di esso "
      "(si misura in Newton).",
    "• Le relazioni di proporzionalità diretta tra grandezze fisiche: se <i>y = k·x</i>, "
      "il rapporto <i>y/x = k</i> è costante.",
]
for item in prereq_items:
    story.append(Paragraph(item, body))

story.append(Paragraph("La legge fondamentale che lega massa e forza peso è:", body))
story.append(Paragraph("<b>F<sub>p</sub> = m · g</b>", formula_style))
story.append(Paragraph(
    "dove <i>g</i> ≈ 9,81 m/s² è l'accelerazione di gravità terrestre (valore atteso teorico).",
    body
))

# ── 3. STRUMENTAZIONE ──
story.append(Paragraph("3. Strumentazione utilizzata", heading1))
str_data = [
    ["Strumento", "Portata", "Sensibilità / Divisione minima"],
    ["Bilancia digitale", "5 kg", "1 g (0,001 kg)"],
    ["Dinamometro rosso", "1 N", "0,01 N"],
    ["Dinamometro verde", "10 N", "0,2 N"],
    ["Pesetti calibrati", "–", "–"],
]
str_table = Table(str_data, colWidths=[5.5*cm, 3.5*cm, 7*cm])
str_table.setStyle(TableStyle([
    ('BACKGROUND', (0,0), (-1,0), colors.HexColor('#1a237e')),
    ('TEXTCOLOR', (0,0), (-1,0), colors.white),
    ('FONTNAME', (0,0), (-1,0), 'Helvetica-Bold'),
    ('FONTSIZE', (0,0), (-1,-1), 10),
    ('ALIGN', (0,0), (-1,-1), 'CENTER'),
    ('VALIGN', (0,0), (-1,-1), 'MIDDLE'),
    ('ROWBACKGROUNDS', (0,1), (-1,-1), [colors.HexColor('#e8eaf6'), colors.white]),
    ('GRID', (0,0), (-1,-1), 0.5, colors.HexColor('#9fa8da')),
    ('TOPPADDING', (0,0), (-1,-1), 5),
    ('BOTTOMPADDING', (0,0), (-1,-1), 5),
]))
story.append(str_table)

# ── 4. PROCEDIMENTO ──
story.append(Paragraph("4. Procedimento sperimentale", heading1))
story.append(Paragraph(
    "Per ogni misura si è proceduto nel seguente modo:",
    body
))
steps = [
    "1. Si è posizionato ciascun pesetto sulla <b>bilancia digitale</b> per misurarne la massa con precisione al grammo.",
    "2. Si è agganciato lo stesso pesetto al <b>dinamometro</b> appropriato (rosso per forze ≤ 1 N, "
       "verde per forze maggiori) e se ne è letta la forza peso indicata.",
    "3. Si è calcolato il <b>rapporto F<sub>p</sub> / m</b> per ciascuna misura, corrispondente al valore sperimentale di <i>g</i>.",
    "4. Al termine si è calcolata la <b>costante media K<sub>m</sub></b> come media aritmetica dei rapporti ottenuti.",
]
for s in steps:
    story.append(Paragraph(s, body))

# ── 5. DATI SPERIMENTALI ──
story.append(Paragraph("5. Dati sperimentali", heading1))
story.append(Paragraph(
    "Nella tabella seguente sono riportate le misure effettuate con i relativi rapporti F<sub>p</sub>/m:",
    body
))
story.append(Spacer(1, 6))

# Dati dalle foto
data_rows = [
    ["Oggetto", "Massa (g)", "Massa (kg)", "Forza peso (N)", "F/m (N/kg)"],
    ["1", "≈ 10", "0,010", "≈ 0,10", "10"],
    ["2", "≈ 20", "0,020", "≈ 0,20", "10"],
    ["3", "≈ 30", "0,030", "≈ 0,30", "10"],
    ["4", "≈ 40", "0,040", "≈ 0,39", "9,5"],
    ["5", "≈ 50", "0,050", "≈ 0,50", "10"],
    ["6", "≈ 61", "0,061", "≈ 0,60", "9,8"],
    ["7", "≈ 70", "0,070", "≈ 0,69", "9,9"],
    ["8", "≈ 79", "0,079", "≈ 0,79", "10"],
]
data_table = Table(data_rows, colWidths=[2.2*cm, 2.5*cm, 2.8*cm, 3.5*cm, 4*cm])
data_table.setStyle(TableStyle([
    ('BACKGROUND', (0,0), (-1,0), colors.HexColor('#1a237e')),
    ('TEXTCOLOR', (0,0), (-1,0), colors.white),
    ('FONTNAME', (0,0), (-1,0), 'Helvetica-Bold'),
    ('FONTSIZE', (0,0), (-1,-1), 10),
    ('ALIGN', (0,0), (-1,-1), 'CENTER'),
    ('VALIGN', (0,0), (-1,-1), 'MIDDLE'),
    ('ROWBACKGROUNDS', (0,1), (-1,-1), [colors.HexColor('#e8eaf6'), colors.white]),
    ('GRID', (0,0), (-1,-1), 0.5, colors.HexColor('#9fa8da')),
    ('TOPPADDING', (0,0), (-1,-1), 5),
    ('BOTTOMPADDING', (0,0), (-1,-1), 5),
]))
story.append(data_table)

# ── 6. ELABORAZIONE ──
story.append(Paragraph("6. Elaborazione dei dati", heading1))
story.append(Paragraph("Calcolo della costante media:", heading2))
story.append(Paragraph(
    "La costante di proporzionalità <i>K</i> è il rapporto tra la forza peso e la massa. "
    "Calcolando la media aritmetica degli 8 valori ottenuti:",
    body
))
story.append(Paragraph(
    "K<sub>m</sub> = (10 + 10 + 10 + 9,5 + 10 + 9,8 + 9,9 + 10) / 8",
    formula_style
))
story.append(Paragraph(
    "<b>K<sub>m</sub> ≈ 9,9 N/kg</b>",
    formula_style
))
story.append(Paragraph(
    "Il valore ottenuto rappresenta la stima sperimentale dell'accelerazione di gravità <i>g</i>.",
    body
))

# Riepilogo risultati
ris_data = [
    ["Costante K (singola misura tipica)", "10 N/kg"],
    ["Costante media K\u2098", "9,9 N/kg"],
    ["Valore teorico atteso di g", "9,81 m/s\u00b2"],
    ["Scarto percentuale", "≈ 0,9 %"],
]
ris_table = Table(ris_data, colWidths=[9*cm, 7*cm])
ris_table.setStyle(TableStyle([
    ('FONTNAME', (0,0), (0,-1), 'Helvetica-Bold'),
    ('FONTSIZE', (0,0), (-1,-1), 10.5),
    ('ALIGN', (1,0), (1,-1), 'CENTER'),
    ('BACKGROUND', (0,0), (-1,-1), colors.HexColor('#e8eaf6')),
    ('GRID', (0,0), (-1,-1), 0.5, colors.HexColor('#9fa8da')),
    ('TOPPADDING', (0,0), (-1,-1), 6),
    ('BOTTOMPADDING', (0,0), (-1,-1), 6),
    ('TEXTCOLOR', (0,0), (-1,-1), colors.HexColor('#1a237e')),
]))
story.append(Spacer(1, 8))
story.append(ris_table)

# ── 7. CONCLUSIONI ──
story.append(Paragraph("7. Conclusioni", heading1))
story.append(Paragraph(
    "L'esperimento ha confermato la relazione di <b>proporzionalità diretta</b> tra massa e forza peso: "
    "all'aumentare della massa, la forza peso aumenta in modo proporzionale, mantenendo "
    "il rapporto F<sub>p</sub>/m pressoché costante.",
    body
))
story.append(Paragraph(
    "Il valore medio della costante di proporzionalità ottenuto è <b>K<sub>m</sub> ≈ 9,9 N/kg</b>, "
    "che coincide con l'accelerazione di gravità terrestre <i>g</i>. "
    "Lo scarto rispetto al valore teorico (9,81 m/s²) è di circa lo 0,9%, "
    "del tutto accettabile considerando la precisione degli strumenti utilizzati "
    "(sensibilità del dinamometro verde: 0,2 N).",
    body
))
story.append(Paragraph(
    "Le piccole variazioni osservate nel rapporto (es. 9,5 per l'oggetto 4) sono riconducibili "
    "all'errore di lettura dello strumento e alla sensibilità limitata del dinamometro. "
    "In conclusione, l'esperimento ha raggiunto pienamente il proprio obiettivo.",
    body
))

story.append(Spacer(1, 16))
story.append(HRFlowable(width="100%", thickness=1, color=colors.HexColor('#9fa8da')))
story.append(Spacer(1, 6))
story.append(Paragraph(
    "<i>Relazione redatta sulla base dei dati raccolti in laboratorio — Fisica, Liceo/ITI</i>",
    ParagraphStyle('footer', parent=styles['Normal'], fontSize=9,
                   textColor=colors.grey, alignment=TA_CENTER)
))

doc.build(story)
print("PDF generato:", OUTPUT)
