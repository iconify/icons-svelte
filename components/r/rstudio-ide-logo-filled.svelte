<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u32k6rn8z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u32k6rn8z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rstudio-ide-logo-filled" {...props}></Icon>
