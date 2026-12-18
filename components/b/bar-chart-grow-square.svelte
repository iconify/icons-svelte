<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/s/sul8xtbfm.css';
import '../../css/m/m-uqvdkie.css';
import '../../css/s/suras-bkc.css';
import '../../css/n/nzkrm8s_u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="sul8xtbfm"/><path class="m-uqvdkie"/><path class="suras-bkc"/><path class="nzkrm8s_u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:bar-chart-grow-square" {...props}></Icon>
