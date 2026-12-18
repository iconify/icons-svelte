<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xobhbuepa.css';
import '../../css/u/uk7hr0bhv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xobhbuepa"/><line x1="10.5" x2="10.5" y1="6.75" y2="11"/><line x1="14" x2="14" y1="5.5" y2="11"/><line x1="17.5" x2="17.5" y1="7.75" y2="11"/><path class="uk7hr0bhv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hand-shield" {...props}></Icon>
