<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vuq7_bbub.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vuq7_bbub"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:chart-radar-solid" {...props}></Icon>
