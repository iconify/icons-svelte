<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/s_fkoeb3h.css';
import '../../css/c/ckv20ma8y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s_fkoeb3h"/><line x1="12" x2="12" y1="5" y2="19"/><path class="ckv20ma8y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:brain" {...props}></Icon>
