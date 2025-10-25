```
fiscalizacao-corregedoria/
├─ package.json
├─ next.config.js
├─ pages/
│  ├─ index.jsx
│  └─ api/
│     ├─ entries.js
│     └─ export-csv.js
├─ lib/
│  └─ supabase.js
└─ README.md
```

---

## Banco de Dados (Supabase)

Crie uma tabela chamada **entries** com as colunas:

| Coluna       | Tipo        | Descrição                         |
|---------------|-------------|-----------------------------------|
| id            | uuid (PK)   | Gerado automaticamente            |
| corregedor    | text        | Nome do corregedor                |
| guarnicao     | text        | Guarnição fiscalizada             |
| data          | timestamptz | Data da fiscalização              |
| tipo          | text        | Tipo de ocorrência                |
| opiniao       | text        | Opinião / resultado               |
| status        | text        | Status da análise (padrão: 'em análise') |

No **Supabase Dashboard**, copie suas chaves:
- URL do projeto
- Chave pública anônima (`anon key`)

E adicione ao **Vercel** como variáveis de ambiente:
```
NEXT_PUBLIC_SUPABASE_URL=https://SEU_PROJETO.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=SUA_CHAVE
```

---

## lib/supabase.js

```js
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY

export const supabase = createClient(supabaseUrl, supabaseAnonKey)
```

---

## pages/api/entries.js (CRUD via Supabase)

```js
import { supabase } from '../../lib/supabase'

export default async function handler(req, res) {
  try {
    if (req.method === 'GET') {
      const { data, error } = await supabase.from('entries').select('*').order('data', { ascending: false })
      if (error) throw error
      return res.status(200).json(data)
    }

    if (req.method === 'POST') {
      const { corregedor, guarnicao, data, tipo, opiniao, status } = req.body
      const { data: inserted, error } = await supabase.from('entries').insert([
        {
          corregedor,
          guarnicao,
          data: data || new Date().toISOString(),
          tipo,
          opiniao,
          status: status || 'em análise'
        }
      ]).select()
      if (error) throw error
      return res.status(201).json(inserted)
    }

    if (req.method === 'PUT') {
      const { id, updates } = req.body
      const { data: updated, error } = await supabase.from('entries').update(updates).eq('id', id).select()
      if (error) throw error
      return res.status(200).json(updated)
    }

    if (req.method === 'DELETE') {
      const { id } = req.query
      const { error } = await supabase.from('entries').delete().eq('id', id)
      if (error) throw error
      return res.status(204).end()
    }

    return res.status(405).end()
  } catch (err) {
    console.error(err)
    res.status(500).json({ error: 'Erro no servidor' })
  }
}
```

---

## pages/api/export-csv.js

```js
import { supabase } from '../../lib/supabase'
import { stringify } from 'csv-stringify'

export default async function handler(req, res) {
  try {
    const { data, error } = await supabase.from('entries').select('*').order('data', { ascending: false })
    if (error) throw error

    res.setHeader('Content-Type', 'text/csv')
    res.setHeader('Content-Disposition', 'attachment; filename="fiscalizacoes.csv"')

    const columns = ['id','corregedor','guarnicao','data','tipo','opiniao','status']
    const stringifier = stringify({ header: true, columns })

    for (const e of data) {
      stringifier.write(e)
    }

    stringifier.pipe(res)
    stringifier.end()
  } catch (err) {
    console.error(err)
    res.status(500).json({ error: 'Erro exportar CSV' })
  }
}
```

---

## pages/index.jsx (Painel Web)

```jsx
import { useEffect, useState } from 'react'

export default function Home() {
  const [entries, setEntries] = useState([])
  const [form, setForm] = useState({ corregedor: '', guarnicao: '', tipo: '', opiniao: '' })

  async function load() {
    const res = await fetch('/api/entries')
    const data = await res.json()
    setEntries(data)
  }

  useEffect(() => { load() }, [])

  async function handleSubmit(e) {
    e.preventDefault()
    await fetch('/api/entries', { method: 'POST', headers: { 'content-type': 'application/json' }, body: JSON.stringify(form) })
    setForm({corregedor:'', guarnicao:'', tipo:'', opiniao:''})
    load()
  }

  async function handleDelete(id) {
    await fetch('/api/entries?id='+id, { method: 'DELETE' })
    load()
  }

  return (
    <main style={{ padding: 24, fontFamily: 'Inter, sans-serif' }}>
      <h1>Fiscalização — Corregedoria</h1>

      <section style={{ marginTop: 20 }}>
        <h2>Registrar fiscalização</h2>
        <form onSubmit={handleSubmit} style={{ display: 'grid', gap: 8, maxWidth: 720 }}>
          <input placeholder="Corregedor responsável" value={form.corregedor} onChange={e=>setForm({...form, corregedor:e.target.value})} required />
          <input placeholder="Guarnição fiscalizada" value={form.guarnicao} onChange={e=>setForm({...form, guarnicao:e.target.value})} required />
          <input placeholder="Tipo de ocorrência" value={form.tipo} onChange={e=>setForm({...form, tipo:e.target.value})} />
          <textarea placeholder="Opinião / Resultado" value={form.opiniao} onChange={e=>setForm({...form, opiniao:e.target.value})} />
          <div style={{ display: 'flex', gap: 8 }}>
            <button type="submit">Salvar</button>
            <a href="/api/export-csv"><button type="button">Exportar CSV</button></a>
          </div>
        </form>
      </section>

      <section style={{ marginTop: 36 }}>
        <h2>Relatórios</h2>
        <table border="1" cellPadding="8" style={{ borderCollapse: 'collapse', marginTop: 8 }}>
          <thead>
            <tr>
              <th>Data</th><th>Corregedor</th><th>Guarnição</th><th>Tipo</th><th>Opinião</th><th>Status</th><th>Ação</th>
            </tr>
          </thead>
          <tbody>
            {entries.map(e => (
              <tr key={e.id}>
                <td>{new Date(e.data).toLocaleString()}</td>
                <td>{e.corregedor}</td>
                <td>{e.guarnicao}</td>
                <td>{e.tipo}</td>
                <td style={{ maxWidth: 320 }}>{e.opiniao}</td>
                <td>{e.status}</td>
                <td><button onClick={()=>handleDelete(e.id)}>Excluir</button></td>
              </tr>
            ))}
          </tbody>
        </table>
      </section>
    </main>
  )
}
```
