<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zlwy-2b1x.css';
import '../../css/h/htszbdcbv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zlwy-2b1x"/><line x1="12" x2="12" y1="14" y2="19"/><line x1="3" x2="21" y1="19" y2="19"/><circle class="htszbdcbv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:milestone" {...props}></Icon>
