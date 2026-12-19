<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/lve9hubbw.css';
import '../../css/l/lajzl5bbl.css';
import '../../css/p/p5yhjj79m.css';
import '../../css/a/aorf3qbcf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lve9hubbw"/><path class="lajzl5bbl"/><path class="p5yhjj79m"/><path class="aorf3qbcf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:textalign-right-outline" {...props}></Icon>
