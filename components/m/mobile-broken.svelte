<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/ynl-19bec.css';
import '../../css/q/q8hrzrbjh.css';
import '../../css/f/fp3ltsh0v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ynl-19bec"/><path class="q8hrzrbjh"/><path class="fp3ltsh0v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:mobile-broken" {...props}></Icon>
