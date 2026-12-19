<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zpqp8ub3d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zpqp8ub3d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:window-glass" {...props}></Icon>
