<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/v/vvx5l5bez.css';
import '../../css/b/b4njj10-f.css';
import '../../css/c/chqmcgefu.css';
import '../../css/u/uo1vpob4j.css';
import '../../css/s/sa1q8ye8b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="vvx5l5bez"/><path class="b4njj10-f"/><path class="chqmcgefu"/><path class="uo1vpob4j"/><path class="sa1q8ye8b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:wallet-search" {...props}></Icon>
