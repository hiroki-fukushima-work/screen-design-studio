# Screen Design Studio - Copilot Instructions

## Project Purpose

Screen Design Studio は画面設計ツールではない。

本ツールは以下のメタデータを管理するための開発支援ツールである。

- Domain Definition
- Config Definition
- Screen Definition
- Screen Item Definition

将来的には以下の生成元となる。

- OpenAPI
- React UI
- Spring Boot API
- SQL DDL
- AI Agent Prompt

実装する機能は常に将来のコード生成を考慮すること。

---

# Architecture Principles

## Domain First

画面から設計しない。

Domain
↓
Screen
↓
API
↓
Code Generate

UI固有の情報をドメインへ混在させないこと。

---

## Metadata Driven

業務情報はデータとして管理する。

可能な限り以下へ集約する。

- TSV
- YAML
- JSON

ソースコードに固定値を埋め込まない。

---

## No Database

本ツールではDBを使用しない。

project/
├─ domains.tsv
├─ config-definition.yaml
├─ screenlist.tsv
├─ screens/
└─ layouts/

SQLite等も使用しない。

---

# Technology Stack

Electron
React
TypeScript
MUI
Vite

追加ライブラリ導入時は理由を提示すること。

---

# Source Of Truth

## Domain

domains.tsv を最上位定義とする。

## Config

Enum相当の値はConfigへ集約する。

## Screen

screenlist.tsv で管理する。

## Screen Item

screens/*.tsv で管理する。

---

# Coding Rules

## TypeScript

strict mode を維持すること。

any 禁止。

## Naming Convention

### PascalCase

UserDefinition
DomainDefinition
ScreenDefinition

### camelCase

screenId
domainName
fieldName

### kebab-case

user-list.tsv
organization-edit.tsv

---

# UI Rules

## MUI Priority

独自コンポーネントを作る前に MUI を利用すること。

## Theme

色をハードコードしない。

Themeへ集約すること。

---

# File Rules

## TSV

優先利用する。

理由:
- Git差分確認が容易
- Agentが解析しやすい
- Excelとの相性が良い

## YAML

階層構造を持つ設定に利用する。

---

# Agent Friendly Rules

本ツールはAI Agentとの連携を前提とする。

- TSVが読みやすい
- YAMLが生成しやすい
- OpenAPIへ変換しやすい
- Promptへ変換しやすい

---

# Future Features

- OpenAPI Generate
- React Generate
- Spring Generate
- Markdown Generate
- AI Prompt Generate

---

# Development Workflow

## Step1 調査

- 既存コード
- 既存定義
- Domain
- Screen

## Step2 設計

- 修正対象ファイル
- 修正内容
- 影響範囲
- リスク

## Step3 実装

既存ルールに従うこと。

## Step4 確認

npm run build

エラーが発生した場合は原因を特定すること。

---

# Important Rule

Screen Design Studio は『システム定義管理ツール』である。

Domain を中心に設計し、Screen は Domain の利用者として扱うこと。

将来的なコード生成を最優先とする。
