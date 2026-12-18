<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mpjuj8bel.css';
import '../../css/l/lpftlcz8l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="mpjuj8bel"/><line x1="12" x2="12" y1="11.5" y2="20.5"/><path class="lpftlcz8l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:gift-open" {...props}></Icon>
