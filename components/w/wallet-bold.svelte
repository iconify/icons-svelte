<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/q/qlhez3etu.css';
import '../../css/e/e_nyvfbvj.css';
import '../../css/m/ma3ee0kgj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qlhez3etu"/><path class="e_nyvfbvj"/><path class="ma3ee0kgj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet-bold" {...props}></Icon>
