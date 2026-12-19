<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h8_aw9x-m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h8_aw9x-m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:stacked-horiz-end" {...props}></Icon>
