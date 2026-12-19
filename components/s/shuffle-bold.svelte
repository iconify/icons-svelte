<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/a4tb45b3q.css';
import '../../css/b/b_kmuccjd.css';
import '../../css/q/qgaau30uz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="a4tb45b3q"/><path class="b_kmuccjd"/><path class="qgaau30uz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shuffle-bold" {...props}></Icon>
