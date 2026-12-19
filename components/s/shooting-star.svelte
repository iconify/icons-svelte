<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zv88p2bbq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zv88p2bbq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shooting-star" {...props}></Icon>
