<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9tr6bcfx.css';
import '../../css/q/q-mhogb-d.css';
import '../../css/o/o2rp0fb0b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="q-mhogb-d"/><path transform="matrix(.5 0 0 .5 6 6)" class="o2rp0fb0b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:play-circle" {...props}></Icon>
