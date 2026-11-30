<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ce_9gdb_y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ce_9gdb_y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:strapi-logo-filled" {...props}></Icon>
