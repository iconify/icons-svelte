<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/lve9hubbw.css';
import '../../css/i/i3b2rcg4v.css';
import '../../css/p/p5yhjj79m.css';
import '../../css/e/e13af0b9p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lve9hubbw"/><path class="i3b2rcg4v"/><path class="p5yhjj79m"/><path class="e13af0b9p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:textalign-left-outline" {...props}></Icon>
