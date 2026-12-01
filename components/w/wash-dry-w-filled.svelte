<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wqn74ybpi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wqn74ybpi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:wash-dry-w-filled" {...props}></Icon>
