<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yokg42lef.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yokg42lef"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:bitcoin" {...props}></Icon>
