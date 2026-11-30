<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/ze_8vhbax.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ze_8vhbax"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ros-logo" {...props}></Icon>
