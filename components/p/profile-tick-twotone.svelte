<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/igyb4ubbz.css';
import '../../css/r/rdoo6ab_k.css';
import '../../css/n/nowwtabic.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="igyb4ubbz"/><path class="rdoo6ab_k"/><path class="nowwtabic"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:profile-tick-twotone" {...props}></Icon>
