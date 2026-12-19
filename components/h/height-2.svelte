<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e64xcdczs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e64xcdczs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:height-2" {...props}></Icon>
