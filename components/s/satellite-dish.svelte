<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/chn0r34gv.css';
import '../../css/l/ljye92bid.css';
import '../../css/e/els9bbcbk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="chn0r34gv"/><line x1="11" x2="14.5" y1="10" y2="6.5"/><circle class="ljye92bid"/><path class="els9bbcbk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:satellite-dish" {...props}></Icon>
