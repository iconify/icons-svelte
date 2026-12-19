<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s72p3etbr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s72p3etbr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sun-3" {...props}></Icon>
