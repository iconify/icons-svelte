<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mvy2mlblk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mvy2mlblk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:meteor-2" {...props}></Icon>
