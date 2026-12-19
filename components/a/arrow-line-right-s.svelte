<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/li435_bzf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="li435_bzf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-line-right-s" {...props}></Icon>
