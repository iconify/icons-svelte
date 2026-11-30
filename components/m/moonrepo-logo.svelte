<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/me3xv0b3a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="me3xv0b3a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:moonrepo-logo" {...props}></Icon>
