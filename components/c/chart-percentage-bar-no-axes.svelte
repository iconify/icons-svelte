<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x2j7d8bwn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x2j7d8bwn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-percentage-bar-no-axes" {...props}></Icon>
