<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ccgtizq0e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ccgtizq0e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:palette" {...props}></Icon>
