<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/ho8n2cfri.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ho8n2cfri"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:vercel-logo" {...props}></Icon>
