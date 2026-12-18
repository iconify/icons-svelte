<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lwfmveb9y.css';
import '../../css/a/a2j_u00su.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lwfmveb9y"/><line x1="6" x2="18" y1="7" y2="7"/><path class="a2j_u00su"/><line x1="7.25" x2="16.75" y1="16.5" y2="16.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:water-tower" {...props}></Icon>
