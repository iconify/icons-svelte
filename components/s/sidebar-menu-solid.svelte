<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y6o0v5_td.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y6o0v5_td"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:sidebar-menu-solid" {...props}></Icon>
