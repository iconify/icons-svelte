<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nwuiqlb4q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nwuiqlb4q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:netdata-logo-filled" {...props}></Icon>
