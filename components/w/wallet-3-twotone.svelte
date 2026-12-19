<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pfvibl_fy.css';
import '../../css/l/li3wkdi3p.css';
import '../../css/k/k-8309blu.css';
import '../../css/q/qgwaaqqva.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pfvibl_fy"/><path class="li3wkdi3p"/><path class="k-8309blu"/><path class="qgwaaqqva"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet-3-twotone" {...props}></Icon>
