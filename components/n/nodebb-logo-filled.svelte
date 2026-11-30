<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dc-6s81yp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dc-6s81yp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nodebb-logo-filled" {...props}></Icon>
