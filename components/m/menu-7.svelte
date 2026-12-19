<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i4c7jvb4r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i4c7jvb4r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:menu-7" {...props}></Icon>
