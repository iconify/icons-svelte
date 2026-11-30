<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ynvl2vb5s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ynvl2vb5s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rive-logo-filled" {...props}></Icon>
