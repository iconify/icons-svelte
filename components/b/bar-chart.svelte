<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/g/g3d6scb3j.css';
import '../../css/e/exq_kdb5r.css';
import '../../css/k/ki2p9ebdy.css';
import '../../css/n/n0yqno39l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="g3d6scb3j"/><path class="exq_kdb5r"/><path class="ki2p9ebdy"/><path class="n0yqno39l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:bar-chart" {...props}></Icon>
