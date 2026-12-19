<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g7-62-_2e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g7-62-_2e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:earth-arrow-left" {...props}></Icon>
