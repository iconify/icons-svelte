<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fz9um3bxz.css';
import '../../css/l/l-hq0_l7f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fz9um3bxz"/><line x1="12" x2="12" y1="6.5" y2="20.5"/><path class="l-hq0_l7f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:documentation" {...props}></Icon>
