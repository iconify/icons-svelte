<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/taj2pgdbx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="taj2pgdbx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-image-ai" {...props}></Icon>
