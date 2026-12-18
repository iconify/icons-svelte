<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/uavstsbod.css';
import '../../css/n/ndvehac9l.css';
import '../../css/m/mpmupos2x.css';
import '../../css/l/lbnarrbon.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uavstsbod"/><circle class="ndvehac9l"/><path class="mpmupos2x"/><circle class="lbnarrbon"/><line x1="10" x2="14" y1="10" y2="10"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:binoculars" {...props}></Icon>
