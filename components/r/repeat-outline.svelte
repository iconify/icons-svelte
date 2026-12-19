<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/faa7qjbxg.css';
import '../../css/z/z20hnhknd.css';
import '../../css/g/g9ybzdb-j.css';
import '../../css/i/i59g3gnzy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="faa7qjbxg"/><path class="z20hnhknd"/><path class="g9ybzdb-j"/><path class="i59g3gnzy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:repeat-outline" {...props}></Icon>
