import requests
from bs4 import BeautifulSoup
from openpyxl import Workbook
import smtplib
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
from email.mime.base import MIMEBase
from email import encoders

def São Paulo(SP):
    url = f"https://www.ibge.gov.br/estatisticas-novoportal/sociais/populacao/9103-estimativas-de-populacao.html?=&t=resultados"
    resposta = requests.get(url)
    soup = BeautifulSoup(resposta.text, 'html.parser')

    return informacoes_estado

def gerar_planilha_excel(SP):
    workbook = Workbook()
    planilha = workbook.active

    nome_arquivo = 'informacoes_estado.xlsx'
    workbook.save(nome_arquivo)
    return nome_arquivo

def enviar_email(informacoes_estado.xlsx, marcos.santossilvamrsgmail.com):
    email_remetente = 'marcos.santossilvamrs@gmail.com'
    senha = ''

    assunto = 'Informações dos Estados do Brasil'
    mensagem = 'Segue em anexo o arquivo com as informações dos estados do Brasil.'

    msg = MIMEMultipart()
    msg['From'] = email_remetente
    msg['To'] = email_destinatario
    msg['Subject'] = assunto

    msg.attach(MIMEText(mensagem, 'plain'))

    anexo = open(nome_arquivo, 'rb')

    parte = MIMEBase('application', 'octet-stream')
    parte.set_payload((anexo).read())
    encoders.encode_base64(parte)
    parte.add_header('Content-Disposition', "attachment; filename= %s" % nome_arquivo)

    msg.attach(parte)

    servidor_smtp = smtplib.SMTP('smtp.gmail.com', 587)
    servidor_smtp.starttls()
    servidor_smtp.login(email_remetente, senha)
    texto = msg.as_string()
    servidor_smtp.sendmail(email_remetente, email_destinatario, texto)
    servidor_smtp.quit()

***

***

***
