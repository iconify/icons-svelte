<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t12tw_n4o.css';
import '../../css/d/dvgga9l2z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t12tw_n4o"/><path class="dvgga9l2z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:alert-triangle-duo-stroke" {...props}></Icon>
