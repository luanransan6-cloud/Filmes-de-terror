import React, { useState } from "react";

// Exemplo de IA simulada (você pode integrar com OpenAI depois)
const gerarFilmes = async (estilo) => {
  // Aqui você pode substituir por chamada real à API do OpenAI
  const filmesExemplo = {
    "terror": ["O Iluminado", "Invocação do Mal", "It - A Coisa", "Hereditário", "O Exorcista"],
    "acao": ["Vingadores", "John Wick", "Mad Max", "Gladiador", "Matrix"],
    "comedia": ["Se Beber, Não Case", "A Grande Família", "Superbad", "As Branquelas", "Escola de Rock"],
    "romance": ["Diário de uma Paixão", "Titanic", "Como Eu Era Antes de Você", "A Culpa é das Estrelas", "Simplesmente Acontece"],
  };
  
  // Simulação de "IA"
  return filmesExemplo[estilo.toLowerCase()] || [
    "Filme 1", "Filme 2", "Filme 3", "Filme 4", "Filme 5"
  ];
};

export default function SugestaoFilmes() {
  const [estilo, setEstilo] = useState("");
  const [sugestoes, setSugestoes] = useState([]);
  const [loading, setLoading] = useState(false);

  const handleSubmit = async (e) => {
    e.preventDefault();
    if (!estilo.trim()) return;

    setLoading(true);
    const filmes = await gerarFilmes(estilo);
    setSugestoes(filmes);
    setLoading(false);
  };

  return (
    <div className="min-h-screen bg-gray-100 flex flex-col items-center justify-center p-6">
      <div className="bg-white p-6 rounded-2xl shadow-lg w-full max-w-xl">
        <h1 className="text-3xl font-bold text-center mb-4">Descubra Filmes com IA</h1>
        <p className="text-center text-gray-600 mb-6">
          Digite o estilo de filme que você quer assistir e receba várias sugestões!
        </p>

        <form onSubmit={handleSubmit} className="flex flex-col gap-4">
          <input
            type="text"
            placeholder="Ex: terror, ação, comédia, romance..."
            value={estilo}
            onChange={(e) => setEstilo(e.target.value)}
            className="p-3 border rounded text-lg"
          />
          <button
            type="submit"
            className="bg-indigo-600 text-white p-3 rounded hover:bg-indigo-700 transition"
          >
            {loading ? "Gerando..." : "Gerar Filmes"}
          </button>
        </form>

        {sugestoes.length > 0 && (
          <div className="mt-6">
            <h2 className="text-2xl font-bold mb-2">Sugestões para "{estilo}"</h2>
            <ul className="list-disc list-inside space-y-1 text-gray-700">
              {sugestoes.map((filme, index) => (
                <li key={index}>{filme}</li>
              ))}
            </ul>
          </div>
        )}
      </div>
    </div>
  );
}
