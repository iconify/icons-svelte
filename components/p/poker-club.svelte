<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xd7wi71op.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xd7wi71op"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:poker-club" {...props}></Icon>
