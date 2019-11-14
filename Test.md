<table style="color: white; border-collapse: collapse;border-style:hidden;margin: 0 auto 0 auto; background: #111111; overflow:auto;width:auto;padding:.2em .6em;">
  <tr>
    <td colspan="2" style="text-align: center">
      <pre style="margin: 0; line-height: 100%; background: transparent"><span style="color: #fb660a; font-weight: bold">class</span> <span style="color: white;">Edge:</span> <span style="color: #ffffff">Comparable&lt;Edge&gt;</span>
</pre>
    </td>
  </tr>
  <tr>
    <td  style="border:none; border-top: 1px solid white;">
      <pre style="margin: 0; line-height: 100%; background: transparent">
        <span style="color: #fb660a; font-weight: bold">val</span> <span style="color: #ffffff; font-weight: bold">endpoints:</span> <span style="color: #ffffff">Pair&lt;Int,</span> <span style="color: #ffffff">Int&gt;</span>
      </pre>
    </td>
    <td style="border:none; border-top: 1px solid white;">
      <pre style="margin: 0; line-height: 125%; background: transparent">
        <span style="color: #008800; font-style: italic; background-color: #0f140f">// das zu verbindene Knotenpaar</span>
       </pre>
    </td>
  </tr>
  <tr>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 100%; background: transparent">
        <span style="color: #fb660a; font-weight: bold">val</span> <span style="color: #ffffff; font-weight: bold">weight:</span> <span style="color: #ffffff">Double</span>
      </pre>
    </td>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 125%; background: transparent">
        <span style="color: #008800; font-style: italic; background-color: #0f140f">// das Gewicht der Kante</span>
       </pre>
    </td>
  </tr>
  <tr>
    <td  style="border:none; ">
      <pre style="margin: 0; line-height: 100%; background: transparent">
        <span style="color: #fb660a; font-weight: bold">fun</span> <span style="color: white">either</span><span style="color: #ffffff">():</span> <span style="color: #ffffff">Int</span>
      </pre>
    </td>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 125%; background: transparent">
        <span style="color: #008800; font-style: italic; background-color: #0f140f">// Index eines beliebigen Knoten</span>
       </pre>
    </td>
  </tr>
  <tr>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 100%; background: transparent">
        <span style="color: #fb660a; font-weight: bold">fun</span> <span style="color: white">other</span><span style="color: #ffffff">(vertex: Int):</span> <span style="color: #ffffff">Int</span>
      </pre>
    </td>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 125%; background: transparent">
        <span style="color: #008800; font-style: italic; background-color: #0f140f">// Index des anderen Knoten</span>
       </pre>
    </td>
  </tr>
  <tr>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 100%; background: transparent">
        <span style="color: #fb660a; font-weight: bold">override</span> <span style="color: #fb660a; font-weight: bold">fun</span> <span style="color: white; font-weight: bold">compareTo</span><span style="color: #ffffff">(other:</span> <span style="color: #ffffff">Edge):</span> <span style="color: #ffffff">Int</span>
      </pre>
    </td>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 100%; background: transparent">
        <span style="color: #008800; font-style: italic; background-color: #0f140f">// Vergleicht das Gewicht zweier Kanten</span>
      </pre>
    </td>
  </tr>
  <tr>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 100%; background: transparent">
        <span style="color: #fb660a; font-weight: bold">override</span> <span style="color: #fb660a; font-weight: bold">fun</span> <span style="color: white; font-weight: bold">toString</span><span style="color: #ffffff">():</span> <span style="color: #ffffff">String</span>
      </pre>
    </td>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 100%; background: transparent; border: none">
        <span style="color: #008800; font-style: italic; background-color: #0f140f">// Repräsentiert Objekt als String</span>
      </pre>
    </td>
  </tr>
</table>

<br>
<table style="color: white; border-collapse: collapse;border-style:hidden;margin: 0 auto 0 auto; background: #111111; overflow:auto;width:auto;padding:.2em .6em;">
  <tr>
    <td colspan="2" style="text-align: center">
      <pre style="margin: 0; line-height: 100%; background: transparent"><span style="color: #fb660a; font-weight: bold">class</span> <span style="color: white;">Graph</span> <span style="color: #ffffff">(<span style="color: #fb660a; font-weight: bold">val</span> verticesSize: Int)</span>
</pre>
    </td>
  </tr>
  <tr>
    <td  style="border:none; border-top: 1px solid white;">
      <pre style="margin: 0; line-height: 100%; background: transparent">
        <span style="color: #fb660a; font-weight: bold">val</span> <span style="color: #ffffff; font-weight: bold">endpoints:</span> <span style="color: #ffffff">Pair&lt;Int,</span> <span style="color: #ffffff">Int&gt;</span>
      </pre>
    </td>
    <td style="border:none; border-top: 1px solid white;">
      <pre style="margin: 0; line-height: 125%; background: transparent">
        <span style="color: #008800; font-style: italic; background-color: #0f140f">// das zu verbindene Knotenpaar</span>
       </pre>
    </td>
  </tr>
  <tr>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 100%; background: transparent">
        <span style="color: #fb660a; font-weight: bold">val</span> <span style="color: #ffffff; font-weight: bold">weight:</span> <span style="color: #ffffff">Double</span>
      </pre>
    </td>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 125%; background: transparent">
        <span style="color: #008800; font-style: italic; background-color: #0f140f">// das Gewicht der Kante</span>
       </pre>
    </td>
  </tr>
  <tr>
    <td  style="border:none; ">
      <pre style="margin: 0; line-height: 100%; background: transparent">
        <span style="color: #fb660a; font-weight: bold">fun</span> <span style="color: white">either</span><span style="color: #ffffff">():</span> <span style="color: #ffffff">Int</span>
      </pre>
    </td>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 125%; background: transparent">
        <span style="color: #008800; font-style: italic; background-color: #0f140f">// Index eines beliebigen Knoten</span>
       </pre>
    </td>
  </tr>
  <tr>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 100%; background: transparent">
        <span style="color: #fb660a; font-weight: bold">fun</span> <span style="color: white">other</span><span style="color: #ffffff">(vertex: Int):</span> <span style="color: #ffffff">Int</span>
      </pre>
    </td>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 125%; background: transparent">
        <span style="color: #008800; font-style: italic; background-color: #0f140f">// Index des anderen Knoten</span>
       </pre>
    </td>
  </tr>
  <tr>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 100%; background: transparent">
        <span style="color: #fb660a; font-weight: bold">override</span> <span style="color: #fb660a; font-weight: bold">fun</span> <span style="color: white; font-weight: bold">compareTo</span><span style="color: #ffffff">(other:</span> <span style="color: #ffffff">Edge):</span> <span style="color: #ffffff">Int</span>
      </pre>
    </td>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 100%; background: transparent">
        <span style="color: #008800; font-style: italic; background-color: #0f140f">// Vergleicht das Gewicht zweier Kanten</span>
      </pre>
    </td>
  </tr>
  <tr>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 100%; background: transparent">
        <span style="color: #fb660a; font-weight: bold">override</span> <span style="color: #fb660a; font-weight: bold">fun</span> <span style="color: white; font-weight: bold">toString</span><span style="color: #ffffff">():</span> <span style="color: #ffffff">String</span>
      </pre>
    </td>
    <td  style="border:none;">
      <pre style="margin: 0; line-height: 100%; background: transparent; border: none">
        <span style="color: #008800; font-style: italic; background-color: #0f140f">// Repräsentiert Objekt als String</span>
      </pre>
    </td>
  </tr>
</table>
