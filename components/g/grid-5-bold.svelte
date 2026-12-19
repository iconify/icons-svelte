<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/bm4qiub5a.css';
import '../../css/i/i83d8acia.css';
import '../../css/k/kv-qjcavn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bm4qiub5a"/><path class="i83d8acia"/><path class="kv-qjcavn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:grid-5-bold" {...props}></Icon>
