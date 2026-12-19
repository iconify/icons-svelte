<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vsad-8bry.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vsad-8bry"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:moon-crescent-horizon" {...props}></Icon>
