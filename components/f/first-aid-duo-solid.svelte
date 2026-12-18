<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/msjeq2b4o.css';
import '../../css/l/l8zy4_b_y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="msjeq2b4o"/><path class="l8zy4_b_y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:first-aid-duo-solid" {...props}></Icon>
