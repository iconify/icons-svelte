<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lp3zrnb_s.css';
import '../../css/j/jztlth9ed.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="lp3zrnb_s"/><rect class="jztlth9ed"/><line x1="9" x2="15" y1="10" y2="10"/><line x1="9" x2="12.5" y1="13.5" y2="13.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:modal" {...props}></Icon>
