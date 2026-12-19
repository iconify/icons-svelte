<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y3hv_obhg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y3hv_obhg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-link-corner" {...props}></Icon>
