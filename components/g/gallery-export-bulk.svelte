<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/icz10ikhc.css';
import '../../css/f/fxan3yb2k.css';
import '../../css/b/beene2b4z.css';
import '../../css/x/xawk-dbzy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="icz10ikhc"/><path class="fxan3yb2k"/><path class="beene2b4z"/><path class="xawk-dbzy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:gallery-export-bulk" {...props}></Icon>
