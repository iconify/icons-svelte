<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/la6a39oen.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="la6a39oen"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:knife" {...props}></Icon>
