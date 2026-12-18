<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nrpqmrc7u.css';
import '../../css/w/wo9keobyf.css';
import '../../css/u/u_szf_rdf.css';
import '../../css/v/vzrum5m6a.css';
import '../../css/b/b888a9e5k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nrpqmrc7u"/><line x1="8" x2="16" y1="5.25" y2="5.25"/><circle class="wo9keobyf"/><circle class="u_szf_rdf"/><circle class="vzrum5m6a"/><circle class="b888a9e5k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pet-bowl" {...props}></Icon>
