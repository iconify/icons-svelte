<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/ojgruz7kq.css';
import '../../css/x/x1w5-yyzy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ojgruz7kq"/><line x1="6.18" x2="21" y1="8.5" y2="8.5"/><path class="x1w5-yyzy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:car-window" {...props}></Icon>
