---
layout: page
title: Projetos
icon: fas fa-code-branch
order: 2
---

Uma seleção de projetos práticos de engenharia de software, simulação, automação, IoT e segurança cibernética.

## Simulação & Sistemas de Defesa

<div class="proj-grid">
  <div class="proj-card">
    <h3>Simuladores Cibernéticos & Defesa</h3>
    <p class="proj-meta">Arquitetura de Sistemas · MBSE · Requisitos</p>
    <p>Atuação em especificação de requisitos, arquitetura e doutrina de treinamento para simuladores de ações cibernéticas (SACi) e apoio ao desenvolvimento de simuladores virtuais e de artilharia (SIMAF 2 e SIS-ASTROS).</p>
    <div class="proj-tags">
      <span>MBSE</span><span>ARCADIA/Capella</span><span>STPA</span><span>Cyber Range</span>
    </div>
  </div>

  <div class="proj-card">
    <h3>Simulação VR/AR para Aviação (CIAvEx)</h3>
    <p class="proj-meta">Simulação Virtual · Realidade Aumentada · Treinamento</p>
    <p>Desenvolvimento de ferramentas de ensino assistido por computador (CBT), Realidade Virtual e Aumentada para instrução de pilotos de helicóptero e mitigação de riscos táticos.</p>
    <div class="proj-tags">
      <span>VR/AR</span><span>Unity</span><span>C#</span><span>Simulação</span>
    </div>
  </div>
</div>

## Automação, IoT & Edge AI

<div class="proj-grid">
  <div class="proj-card">
    <h3>Sistema de Empréstimo de Materiais</h3>
    <p class="proj-meta">Full-Stack · Automação · Self-Service</p>
    <p>Controle de cautela e devolução de equipamentos com integração via webhooks, banco de dados em nuvem e alertas automatizados de prazo via WhatsApp.</p>
    <div class="proj-tags">
      <span>Supabase</span><span>n8n</span><span>AppSheet</span><span>GitHub Pages</span>
    </div>
  </div>

  <div class="proj-card">
    <h3>Edge Computing & Homelab</h3>
    <p class="proj-meta">Infraestrutura · Virtualização · IoT</p>
    <p>Orquestração de laboratórios de pentest e serviços auto-hospedados com monitoramento em tempo real, além de protótipos IoT com sensores e comunicação local.</p>
    <div class="proj-tags">
      <span>Proxmox</span><span>OpenNebula</span><span>Ansible</span><span>Docker</span><span>ESP32/RPi 5</span>
    </div>
  </div>
</div>

## Open Source & Repositórios

* **[SEGSEG](https://github.com/avelin0)** — Contribuições e desenvolvimento em Java.
* **[povirtual](https://github.com/avelin0)** — Projeto desenvolvido em Swift.
* **Notas de Laboratório & Posts:** Acompanhe guias e walkthroughs em [Categorias](/categories/).

<style>
.proj-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1rem;
  margin: 1rem 0 2rem;
}

.proj-card {
  padding: 1.15rem 1.25rem;
  border: 1px solid var(--main-border-color, #dee2e6);
  border-radius: 10px;
  background: var(--card-bg, rgba(128, 128, 128, 0.04));
}

.proj-card h3 {
  margin: 0 0 0.25rem !important;
  font-size: 1.1rem;
}

.proj-meta {
  font-size: 0.82rem;
  color: var(--text-muted-color, #6c757d);
  margin: 0 0 0.65rem;
}

.proj-card p:last-of-type {
  font-size: 0.92rem;
  margin-bottom: 0.8rem;
}

.proj-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

.proj-tags span {
  font-size: 0.72rem;
  font-weight: 600;
  padding: 0.15rem 0.5rem;
  border-radius: 999px;
  border: 1px solid var(--main-border-color, #dee2e6);
}
</style>
