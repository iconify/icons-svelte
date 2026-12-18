<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9tr6bcfx.css';
import '../../css/p/p5d-0pbnv.css';
import '../../css/m/mzv-tac5p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="p5d-0pbnv"/><path transform="matrix(.5 0 0 .5 6 6)" class="mzv-tac5p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:square-arrow-up" {...props}></Icon>
