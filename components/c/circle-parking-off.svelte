<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/auqwl9pap.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="auqwl9pap"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-parking-off" {...props}></Icon>
