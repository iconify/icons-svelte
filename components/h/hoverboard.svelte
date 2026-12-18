<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/e9-7-8-2z.css';
import '../../css/n/njou3pbkr.css';
import '../../css/c/c6tmdd2mc.css';
import '../../css/i/iyom3zkbq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="e9-7-8-2z"/><line x1="12" x2="12" y1="6.75" y2="12.5"/><path class="njou3pbkr"/><rect class="c6tmdd2mc"/><rect class="iyom3zkbq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hoverboard" {...props}></Icon>
