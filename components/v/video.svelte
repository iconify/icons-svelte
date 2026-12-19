<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lomiqkblr.css';
import '../../css/g/gor8febhn.css';
import '../../css/q/q0c4ilbce.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lomiqkblr"/><path class="gor8febhn"/><path class="q0c4ilbce"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:video" {...props}></Icon>
