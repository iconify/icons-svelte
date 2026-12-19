<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/shj8-67ph.css';
import '../../css/f/fnfi0yiwp.css';
import '../../css/s/sw4v-vbpa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="shj8-67ph"/><path class="fnfi0yiwp"/><path class="sw4v-vbpa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:more-2-broken" {...props}></Icon>
