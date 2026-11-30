<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zco01bc_e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zco01bc_e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cachet-logo" {...props}></Icon>
