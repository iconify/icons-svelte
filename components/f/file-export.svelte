<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vlydxd_ei.css';
import '../../css/l/lcgbj077i.css';
import '../../css/l/lzmhjxb-d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vlydxd_ei"/><path class="lcgbj077i"/><line x1="10" x2="21" y1="15" y2="15"/><path class="lzmhjxb-d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:file-export" {...props}></Icon>
