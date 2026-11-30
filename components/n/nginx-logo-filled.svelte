<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hhu5n3b3c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hhu5n3b3c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nginx-logo-filled" {...props}></Icon>
