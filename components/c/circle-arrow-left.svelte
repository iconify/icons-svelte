<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9tr6bcfx.css';
import '../../css/s/seimx55im.css';
import '../../css/g/gn0q0tbqm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="seimx55im"/><path transform="matrix(.5 0 0 .5 6 6)" class="gn0q0tbqm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:circle-arrow-left" {...props}></Icon>
