<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zj14kj5tq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zj14kj5tq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:use-auto-layout" {...props}></Icon>
