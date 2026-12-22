<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/b/bik9i-brk.css';
import '../../css/o/on2pgl2cn.css';
import '../../css/l/ln-jcljti.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="bik9i-brk"/><path class="on2pgl2cn"/><path class="ln-jcljti"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:bookmark-plus" {...props}></Icon>
