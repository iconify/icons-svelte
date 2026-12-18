<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j_gnxebyc.css';
import '../../css/y/y4iexbrvr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j_gnxebyc"/><path class="y4iexbrvr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:medical-thermometer-contrast" {...props}></Icon>
