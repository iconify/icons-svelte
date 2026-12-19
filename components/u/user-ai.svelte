<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cv-x8bp5h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cv-x8bp5h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:user-ai" {...props}></Icon>
