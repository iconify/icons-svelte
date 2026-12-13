<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xrgmnac5n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xrgmnac5n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:playstation-solid" {...props}></Icon>
