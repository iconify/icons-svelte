<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lm33nn-lp.css';
import '../../css/v/vix0g2bha.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lm33nn-lp"/><line x1="12" x2="12" y1="7.5" y2="3"/><path class="vix0g2bha"/><line x1="7" x2="7" y1="14" y2="17.5"/><line x1="12" x2="12" y1="14" y2="17.5"/><line x1="17" x2="17" y1="14" y2="17.5"/><line x1="4.5" x2="19.5" y1="17.5" y2="17.5"/><line x1="3" x2="21" y1="20.5" y2="20.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:embassy" {...props}></Icon>
