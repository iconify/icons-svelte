<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/s/sul8xtbfm.css';
import '../../css/q/qriclg0cx.css';
import '../../css/d/dc9n_o3sn.css';
import '../../css/n/n-rx7cceo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="sul8xtbfm"/><path class="qriclg0cx"/><path class="dc9n_o3sn"/><path class="n-rx7cceo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:bar-chart-square" {...props}></Icon>
