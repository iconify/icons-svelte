<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t1egykbhn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t1egykbhn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:recycle-square-to-square" {...props}></Icon>
