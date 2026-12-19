<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f52rwqbnh.css';
import '../../css/u/uh9wy2s1f.css';
import '../../css/k/k-8309blu.css';
import '../../css/q/qgwaaqqva.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f52rwqbnh"/><path class="uh9wy2s1f"/><path class="k-8309blu"/><path class="qgwaaqqva"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet-3" {...props}></Icon>
