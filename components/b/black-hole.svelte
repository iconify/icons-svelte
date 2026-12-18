<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/ie50qbcyb.css';
import '../../css/l/lm42tabtx.css';
import '../../css/f/fkiylrbun.css';
import '../../css/l/l8zb_ebir.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ie50qbcyb"/><path class="lm42tabtx"/><path class="fkiylrbun"/><path class="l8zb_ebir"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:black-hole" {...props}></Icon>
