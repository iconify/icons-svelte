<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n8d1htbmd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n8d1htbmd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sparkles-3" {...props}></Icon>
