<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tabbq1bxw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tabbq1bxw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:astro-logo-filled" {...props}></Icon>
