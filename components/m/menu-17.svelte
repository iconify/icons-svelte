<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gjo69jbry.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gjo69jbry"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:menu-17" {...props}></Icon>
