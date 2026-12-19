<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/w/w0-gd1blf.css';
import '../../css/u/u14shiw9j.css';
import '../../css/j/jriu23igf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="w0-gd1blf"/><path class="u14shiw9j"/><path class="jriu23igf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shield-search-outline" {...props}></Icon>
