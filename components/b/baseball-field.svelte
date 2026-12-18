<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f-c64gb5k.css';
import '../../css/a/artlr2bsq.css';
import '../../css/r/rfrrxvbhp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f-c64gb5k"/><path class="artlr2bsq"/><circle class="rfrrxvbhp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:baseball-field" {...props}></Icon>
