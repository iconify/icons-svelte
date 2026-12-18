<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bunljwboa.css';
import '../../css/b/brjrdoglr.css';
import '../../css/d/dutxyibgg.css';
import '../../css/t/t8xrmzovo.css';
import '../../css/b/bdbapsbfl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="bunljwboa"/><path class="brjrdoglr"/><line x1="4.5" x2="13.5" y1="14.5" y2="14.5"/><circle class="dutxyibgg"/><circle class="t8xrmzovo"/><circle class="bdbapsbfl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:spray-can" {...props}></Icon>
