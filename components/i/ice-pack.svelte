<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fxhkwd5ew.css';
import '../../css/m/mxq-m3b6p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fxhkwd5ew"/><rect class="mxq-m3b6p"/><line x1="12" x2="12" y1="11.5" y2="17"/><line x1="14.38" x2="9.62" y1="12.88" y2="15.63"/><line x1="14.38" x2="9.62" y1="15.63" y2="12.88"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ice-pack" {...props}></Icon>
