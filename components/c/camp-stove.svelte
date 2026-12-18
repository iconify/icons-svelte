<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gm7ijbwhr.css';
import '../../css/v/v3io3_bqx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gm7ijbwhr"/><line x1="12" x2="12" y1="13.5" y2="16.5"/><line x1="7" x2="17" y1="13.5" y2="13.5"/><path class="v3io3_bqx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:camp-stove" {...props}></Icon>
