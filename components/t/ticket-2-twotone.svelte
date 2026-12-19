<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/alf66tb6j.css';
import '../../css/u/u2no1jbjc.css';
import '../../css/q/qk660rhic.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="alf66tb6j"/><path class="u2no1jbjc"/><path class="qk660rhic"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ticket-2-twotone" {...props}></Icon>
