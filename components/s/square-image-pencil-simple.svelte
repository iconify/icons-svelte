<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bb2jjz_io.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bb2jjz_io"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-image-pencil-simple" {...props}></Icon>
