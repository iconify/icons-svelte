<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/lzpyg_bcp.css';
import '../../css/r/ro2_ci-5l.css';
import '../../css/b/bk9hqfzif.css';
import '../../css/h/hby1-egiu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lzpyg_bcp"/><path class="ro2_ci-5l"/><path class="bk9hqfzif"/><path class="hby1-egiu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-swap-outline" {...props}></Icon>
