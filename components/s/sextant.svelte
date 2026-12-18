<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/tht8ykbnl.css';
import '../../css/p/pjjtesbcd.css';
import '../../css/b/by5inobwr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tht8ykbnl"/><path class="pjjtesbcd"/><line x1="12" x2="14.75" y1="3.5" y2="19.75"/><rect class="by5inobwr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sextant" {...props}></Icon>
