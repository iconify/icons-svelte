<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s_ecacbcd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s_ecacbcd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-image-ai" {...props}></Icon>
