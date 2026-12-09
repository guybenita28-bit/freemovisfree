exports.handler = async (event) => {
  const SUPABASE_URL = "https://supabase.co";
  const SUPABASE_KEY = "sb_publishable_W_RXb-Zl-6qR0r1GnpKGiA_C1FF-rmG";
  
  const path = event.path.replace('/.netlify/functions/api', '');
  const query = event.rawQuery ? `?${event.rawQuery}` : '';
  const targetUrl = `${SUPABASE_URL}${path}${query}`;

  const headers = {
    'apikey': SUPABASE_KEY,
    'Content-Type': 'application/json'
  };
  if (event.headers.authorization) {
    headers['Authorization'] = event.headers.authorization;
  }

  try {
    const response = await fetch(targetUrl, {
      method: event.httpMethod,
      headers: headers,
      body: ['POST', 'PUT', 'PATCH'].includes(event.httpMethod) ? event.body : undefined
    });
    const text = await response.text();
    return {
      statusCode: response.status,
      headers: { 'Content-Type': 'application/json' },
      body: text || '{}'
    };
  } catch (err) {
    return { statusCode: 500, body: JSON.stringify({ message: err.message }) };
  }
};
