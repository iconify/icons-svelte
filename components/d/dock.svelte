<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/laqhzhfci.css';
import '../../css/h/hfqhpkbsv.css';
import '../../css/l/ltnvobcrk.css';
import '../../css/g/g4h0dg6wv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="laqhzhfci"/><rect class="hfqhpkbsv"/><rect class="ltnvobcrk"/><rect class="g4h0dg6wv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:dock" {...props}></Icon>
