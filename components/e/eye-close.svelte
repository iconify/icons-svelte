<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zpy6j-b9z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zpy6j-b9z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:eye-close" {...props}></Icon>
