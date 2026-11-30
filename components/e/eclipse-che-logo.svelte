<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aoklmhb_r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aoklmhb_r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:eclipse-che-logo" {...props}></Icon>
