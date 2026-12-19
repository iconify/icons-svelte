<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/p5l4bky5d.css';
import '../../css/t/txvzdv1jj.css';
import '../../css/d/dhiqesbiy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="p5l4bky5d"/><path class="txvzdv1jj"/><path class="dhiqesbiy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:hex-hex-bulk" {...props}></Icon>
