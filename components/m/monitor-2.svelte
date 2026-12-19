<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nl994qbcv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nl994qbcv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:monitor-2" {...props}></Icon>
