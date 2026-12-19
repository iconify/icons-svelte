<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j30jxnbsk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j30jxnbsk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:earth-refresh" {...props}></Icon>
