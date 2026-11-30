<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gy-wu1bcd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gy-wu1bcd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pine-script-logo" {...props}></Icon>
