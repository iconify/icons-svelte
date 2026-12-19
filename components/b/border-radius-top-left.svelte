<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/ssxgfsbln.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ssxgfsbln"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-radius-top-left" {...props}></Icon>
