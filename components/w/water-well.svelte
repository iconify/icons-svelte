<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lf5umobcy.css';
import '../../css/j/jlv-igb6l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lf5umobcy"/><line x1="6.5" x2="17.5" y1="9.5" y2="9.5"/><line x1="12" x2="12" y1="9.5" y2="11.5"/><rect class="jlv-igb6l"/><line x1="5" x2="19" y1="17.25" y2="17.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:water-well" {...props}></Icon>
