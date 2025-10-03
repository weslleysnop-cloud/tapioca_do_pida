import { useState, useEffect } from "react";
import { motion } from "framer-motion";
import { ShoppingCart } from "lucide-react";

export default function App() {
  const [cart, setCart] = useState([]);

  useEffect(() => {
    const savedCart = localStorage.getItem("cart");
    if (savedCart) setCart(JSON.parse(savedCart));
  }, []);

  useEffect(() => {
    localStorage.setItem("cart", JSON.stringify(cart));
  }, [cart]);

  const addToCart = (product) => {
    setCart((prev) => {
      const exists = prev.find((item) => item.id === product.id);
      if (exists) {
        return prev.map((item) =>
          item.id === product.id ? { ...item, qty: item.qty + 1 } : item
        );
      }
      return [...prev, { ...product, qty: 1 }];
    });
  };

  const updateQty = (id, amount) => {
    setCart((prev) =>
      prev
        .map((item) =>
          item.id === id ? { ...item, qty: Math.max(1, item.qty + amount) } : item
        )
        .filter((item) => item.qty > 0)
    );
  };

  const clearCart = () => setCart([]);

  const products = [
    {
      id: 1,
      name: "Massa de Tapioca Caseira 1kg",
      description: "Pacote de 1kg de massa de tapioca fresca, pronta para preparar em casa.",
      price: 10,
      image: "https://images.unsplash.com/photo-1604908177225-6ecf048e6a4a?auto=format&fit=crop&w=600&q=80",
    },
  ];

  return (
    <div className="bg-red-50 min-h-screen text-gray-900">
      {/* Header */}
      <header className="bg-red-600 text-white p-4 shadow-md flex justify-between items-center">
        <h1 className="text-2xl font-bold">Tapioca do Pida</h1>
        <div className="flex items-center space-x-2">
          <ShoppingCart />
          <span>{cart.reduce((acc, item) => acc + item.qty, 0)}</span>
        </div>
      </header>

      {/* Hero */}
      <section className="text-center py-12 bg-red-100">
        <motion.h2
          initial={{ opacity: 0, y: -20 }}
          animate={{ opacity: 1, y: 0 }}
          className="text-4xl font-bold text-red-700"
        >
          Massa de Tapioca Caseira
        </motion.h2>
        <p className="mt-4 text-lg">Direto da cozinha para sua casa. Fresca, prática e saborosa!</p>
      </section>

      {/* Product */}
      <section className="p-8 grid grid-cols-1 md:grid-cols-2 gap-8 max-w-5xl mx-auto">
        {products.map((product) => (
          <motion.div
            key={product.id}
            initial={{ opacity: 0, y: 30 }}
            animate={{ opacity: 1, y: 0 }}
            className="bg-white p-6 rounded-2xl shadow-md flex flex-col items-center"
          >
            <img
              src={product.image}
              alt={product.name}
              className="w-64 h-64 object-cover rounded-xl"
            />
            <h3 className="text-2xl font-bold mt-4">{product.name}</h3>
            <p className="mt-2 text-gray-600">{product.description}</p>
            <p className="mt-4 text-xl font-semibold text-red-600">R$ {product.price},00</p>
            <button
              onClick={() => addToCart(product)}
              className="mt-4 bg-red-600 text-white px-6 py-2 rounded-xl hover:bg-red-700 transition"
            >
              Adicionar ao Carrinho
            </button>
          </motion.div>
        ))}
      </section>

      {/* Cart */}
      <section className="p-8 max-w-3xl mx-auto">
        <h2 className="text-2xl font-bold mb-4">Carrinho</h2>
        {cart.length === 0 ? (
          <p>Seu carrinho está vazio.</p>
        ) : (
          <div className="bg-white p-6 rounded-2xl shadow-md">
            {cart.map((item) => (
              <div key={item.id} className="flex justify-between items-center mb-4">
                <span>{item.name}</span>
                <div className="flex items-center space-x-2">
                  <button
                    onClick={() => updateQty(item.id, -1)}
                    className="px-2 bg-red-200 rounded"
                  >
                    -
                  </button>
                  <span>{item.qty}</span>
                  <button
                    onClick={() => updateQty(item.id, 1)}
                    className="px-2 bg-red-200 rounded"
                  >
                    +
                  </button>
                </div>
                <span>R$ {item.price * item.qty},00</span>
              </div>
            ))}
            <hr className="my-4" />
            <p className="text-right font-bold text-lg">
              Total: R$ {cart.reduce((acc, item) => acc + item.price * item.qty, 0)},00
            </p>
            <div className="flex justify-between mt-4">
              <button
                onClick={clearCart}
                className="bg-gray-300 px-4 py-2 rounded-xl hover:bg-gray-400"
              >
                Limpar Carrinho
              </button>
              <button className="bg-red-600 text-white px-6 py-2 rounded-xl hover:bg-red-700">
                Finalizar Compra
              </button>
            </div>
          </div>
        )}
      </section>

      {/* Footer */}
      <footer className="bg-red-600 text-white text-center p-4 mt-8">
        <p>&copy; 2025 Tapioca do Pida - Todos os direitos reservados.</p>
      </footer>
    </div>
  );
}
