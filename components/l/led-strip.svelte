<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/iatx385-g.css';
import '../../css/x/xn6e38btf.css';
import '../../css/k/k5cuun4bu.css';
import '../../css/p/pzho6vrsz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="iatx385-g"/><circle class="xn6e38btf"/><circle class="k5cuun4bu"/><circle class="pzho6vrsz"/><line x1="7" x2="7" y1="3.5" y2="6"/><line x1="12" x2="12" y1="3.5" y2="6"/><line x1="17" x2="17" y1="3.5" y2="6"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:led-strip" {...props}></Icon>
