<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/prowd6v0a.css';
import '../../css/w/wm77vpb3n.css';
import '../../css/e/e8epybjds.css';
import '../../css/m/muh2glplc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="prowd6v0a"/><path class="wm77vpb3n"/><path class="e8epybjds"/><path class="muh2glplc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ok-outline" {...props}></Icon>
