<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xdvdacbjx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xdvdacbjx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:text-height" {...props}></Icon>
