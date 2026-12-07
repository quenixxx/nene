import { useState, useEffect } from "react";
import Web3 from "web3";
import daoABI from "./daoABI.json";
import tokenABI from "./tokenABI.json";

const DAO = "АДРЕС_DAO";
const ZERO = "0x0000000000000000000000000000000000000000";

const web3 = new Web3("http://127.0.0.1:8545");
const dao = new web3.eth.Contract(daoABI, DAO);

const token = n => web3.utils.toWei(n, 12);
const format = n => web3.utils.fromWei(n, 12);
const eth = n => web3.utils.toWei(n, "ether");

const kinds = ["Инвестиции", "Доп. инвестиции", "Добавить участника",
  "Исключить участника", "Управление PROFI", "Управление RTK"];

const rules = ["Простое", "Супербольшинство", "По весу"];

const states = ["Ожидание", "Активно", "Отменено", "Отклонено",
  "Принято", "В очереди", "Истекло", "Исполнено"];

export default function App() {
  const [account, setAccount] = useState("");
  const [data, setData] = useState({ proposals: [], members: [], history: [], notes: [] });
  const [message, setMessage] = useState("");
  const [busy, setBusy] = useState(false);

  async function connect() {
    try {
      const accounts = await window.ethereum.request({
        method: "eth_requestAccounts"
      });
      setAccount(accounts[0]);
    } catch (e) {
      setMessage(e.message);
    }
  }

  // Получение данных

  async function load() {
    const member = account
      ? await dao.methods.members(account).call()
      : false;

    const tokenAddress = await (
      member ? dao.methods.profi() : dao.methods.rtk()
    ).call();

    const t = new web3.eth.Contract(tokenABI, tokenAddress);

    const balance = account
      ? format(await t.methods.balanceOf(account).call())
      : "0";

    const fund = web3.utils.fromWei(
      await web3.eth.getBalance(DAO), "ether"
    );

    const events = await dao.getPastEvents("ProposalCreated", {
      fromBlock: 0, toBlock: "latest"
    });

    const proposals = [];

    for (const { returnValues: e } of events) {
      const id = String(e.proposalId);
      const p = await dao.methods.proposals(id).call();

      proposals.push({
        ...p, ...e, id,
        state: Number(await dao.methods.state(id).call()),
        priority: String(await dao.methods.proposalPriority(id).call())
      });
    }

    const history = account ? await dao.getPastEvents("RTKContributed", {
      filter: { supporter: account },
      fromBlock: 0, toBlock: "latest"
    }) : [];

    // Получаем список участников
    const profi = new web3.eth.Contract(
      tokenABI, await dao.methods.profi().call()
    );

    const mints = await profi.getPastEvents("Transfer", {
      filter: { from: ZERO },
      fromBlock: 0, toBlock: "latest"
    });

    const addresses = [
      ...mints.map(e => e.returnValues.to),
      ...proposals.filter(p => Number(p.kind) === 2).map(p => p.target)
    ];

    const members = [];

    for (const a of new Set(addresses.map(a => a.toLowerCase()))) {
      if (await dao.methods.members(a).call()) members.push(a);
    }

    setData(old => ({
      member, balance, fund, tokenAddress, proposals, history, members,
      notes: [
        ...proposals.filter(p =>
          old.proposals.find(x => x.id === p.id)?.state !== p.state
        ).map(p => p.description + ": " + states[p.state]),
        ...old.notes
      ]
    }));
  }

  useEffect(() => {
    const refresh = () => load().catch(e => setMessage(e.message));
    refresh();
    const timer = setInterval(refresh, 5000);
    return () => clearInterval(timer);
  }, [account]);

  useEffect(() => {
    if (!window.ethereum) return;

    const change = a => setAccount(a[0] || "");
    window.ethereum.on("accountsChanged", change);

    return () => window.ethereum.removeListener("accountsChanged", change);
  }, []);

  // Отправка транзакций

  async function run(fn) {
    if (!account || busy) return;

    setBusy(true);

    try {
      const wallet = new Web3(window.ethereum);

      if (await wallet.eth.getChainId() !== await web3.eth.getChainId())
        throw new Error("Выберите сеть Geth");

      const d = new wallet.eth.Contract(daoABI, DAO);
      const t = new wallet.eth.Contract(tokenABI, data.tokenAddress);

      async function send(method, value = "0") {
        const gas = await method.estimateGas({ from: account, value });

        await method.send({
          from: account,
          value,
          gas: gas * 12n / 10n
        });
      }

      await fn(d, t, send);
      setMessage("Готово");
      await load();
    } catch (e) {
      setMessage(e.message);
    } finally {
      setBusy(false);
    }
  }

  function ask(text, value = "") {
    const result = prompt(text, value);
    if (result === null) throw new Error("Отменено");
    return result;
  }

  // Создание предложения

  function create() {
    run(async (d, t, send) => {
      const k = Number(ask("Тип предложения 0-5"));
      const r = k < 2 ? 2 : ask("Правило: 0 — простое, 1 — супер");
      const target = k === 5 ? ZERO : ask("Адрес");
      const n = [0, 1, 4, 5].includes(k) ? ask("Количество") : "0";

      const amount = k < 2 ? eth(n) : k === 4 ? token(n) : n;

      await send(d.methods.createProposal(
        k, r, target, amount,
        ask("Время в секундах", "300"),
        ask("Описание"),
        ask("Приоритет", "0")
      ));
    });
  }

  // Голосование

  function vote(id, yes) {
    run(async (d, t, send) => {
      const amount = token(ask("Количество PROFI"));

      await send(t.methods.approve(DAO, amount));
      await send(d.methods.vote(id, yes, amount));
    });
  }

  // Покупка RTK

  function buy() {
    run(async (d, t, send) => {
      const n = ask("Количество RTK");
      await send(d.methods.buyRTK(n), eth(n));
    });
  }

  // Делегирование RTK

  function support(id) {
    run(async (d, t, send) => {
      const member = ask("Адрес участника");
      const amount = token(ask("Количество RTK"));

      await send(t.methods.approve(DAO, amount));
      await send(d.methods.supportVote(id, member, amount));
    });
  }

  // Отмена и исполнение

  function cancel(id) {
    run((d, t, send) => send(d.methods.cancelProposal(id)));
  }

  function execute(p) {
    run((d, t, send) => send(d.methods.execute(
      p.targets, p.values, p.calldatas, p.descriptionHash
    )));
  }

  function show(p) {
    return (
      <div key={p.id}>
        <hr />
        <h3>{p.description}</h3>
        <p>Тип: {kinds[Number(p.kind)]}</p>
        <p>Правило: {rules[Number(p.rule)]}</p>
        <p>Статус: {states[p.state]}</p>
        <p>Автор: {p.author}</p>
        <p>Цель: {p.target}</p>
        <p>Сумма: {
          Number(p.kind) < 2
            ? web3.utils.fromWei(p.amount, "ether") + " ETH"
            : Number(p.kind) === 4
              ? format(p.amount) + " PROFI"
              : Number(p.kind) === 5 ? "1/" + String(p.amount) : "—"
        }</p>
        <p>Приоритет: {p.priority}</p>
        <p>Конец: {new Date(Number(p.endTime) * 1000).toLocaleString()}</p>

        <p>За: {format(p.yesWeight)}</p>
        <p>Против: {format(p.noWeight)}</p>

        {account && p.state === 1 && data.member && <>
          <button onClick={() => vote(p.id, true)}>За</button>
          <button onClick={() => vote(p.id, false)}>Против</button>
        </>}

        {account && p.state === 1 && !data.member &&
          <button onClick={() => support(p.id)}>Делегировать</button>}

        {account && p.state < 2 &&
          p.author.toLowerCase() === account.toLowerCase() &&
          <button onClick={() => cancel(p.id)}>Отменить</button>}

        {account && data.member && p.state === 4 &&
          <button onClick={() => execute(p)}>Исполнить</button>}
      </div>
    );
  }

  return (
    <main>
      <h1>VentureDAO</h1>

      <button onClick={connect}>Подключить MetaMask</button>
      <button onClick={() => setAccount("")}>Выйти</button>

      <p>{account || "Гость"}</p>
      <p>{message}</p>
      <p>Фонд: {data.fund} ETH</p>

      <fieldset disabled={busy}>

        {account && <>
          <p>Роль: {data.member ? "Участник DAO" : "Не участник"}</p>
          <p>Баланс: {data.balance} {data.member ? "PROFI" : "RTK"}</p>

          {data.member
            ? <button onClick={create}>Создать предложение</button>
            : <button onClick={buy}>Купить RTK</button>}

          <h2>Активные предложения</h2>
          {data.proposals.filter(p => p.state < 2).map(show)}

          <h2>Уведомления</h2>
          {data.notes.map((n, i) => <p key={i}>{n}</p>)}

          <h2>Мои делегирования</h2>
          {data.history.map(({ returnValues: e }, i) => (
            <p key={i}>{e.member} — {format(e.amount)} RTK</p>
          ))}
        </>}

        <h2>История решений</h2>
        {data.proposals.filter(p =>
          data.member ? p.state > 1 : [4, 5, 7].includes(p.state)
        ).map(show)}

        {data.member && <>
          <h2>Участники DAO</h2>
          {data.members.map(a => <p key={a}>{a}</p>)}
        </>}

      </fieldset>
    </main>
  );
}