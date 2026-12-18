<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dzpl5nbvr.css';
import '../../css/x/x5dhqgrmg.css';
import '../../css/d/d1e7m7nar.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dzpl5nbvr"/><path class="x5dhqgrmg"/><path class="d1e7m7nar"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:shuffle" {...props}></Icon>
