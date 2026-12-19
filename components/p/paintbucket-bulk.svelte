<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/z/zaqzt_mgd.css';
import '../../css/o/ogvm2zbgs.css';
import '../../css/d/dwrhg-b5z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="zaqzt_mgd"/><path class="ogvm2zbgs"/><path class="dwrhg-b5z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:paintbucket-bulk" {...props}></Icon>
