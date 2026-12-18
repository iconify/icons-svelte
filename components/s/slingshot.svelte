<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lucp7y8yf.css';
import '../../css/a/auvlp_nbv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lucp7y8yf"/><line x1="7.25" x2="10" y1="5.5" y2="8.63"/><line x1="16.75" x2="14" y1="5.5" y2="8.63"/><rect class="auvlp_nbv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:slingshot" {...props}></Icon>
