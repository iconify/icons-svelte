<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/iiqkhfbwa.css';
import '../../css/o/o6tr8k-sm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="iiqkhfbwa"/><line x1="14.5" x2="14.5" y1="12" y2="17"/><path class="o6tr8k-sm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:coins" {...props}></Icon>
