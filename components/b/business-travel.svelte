<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/ea8uqabaz.css';
import '../../css/i/i7puphtoo.css';
import '../../css/d/d2mfbvbtf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ea8uqabaz"/><path class="i7puphtoo"/><line x1="2.75" x2="15.75" y1="15" y2="15"/><path class="d2mfbvbtf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:business-travel" {...props}></Icon>
