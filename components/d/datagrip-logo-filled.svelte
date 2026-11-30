<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mneaychfz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mneaychfz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:datagrip-logo-filled" {...props}></Icon>
