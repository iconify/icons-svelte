<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rdb027bkr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rdb027bkr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:scan-text" {...props}></Icon>
