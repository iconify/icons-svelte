<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tni2b9ceg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tni2b9ceg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-user-close" {...props}></Icon>
