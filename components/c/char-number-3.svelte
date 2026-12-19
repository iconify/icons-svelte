<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qt7dz0ouf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qt7dz0ouf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-number-3" {...props}></Icon>
