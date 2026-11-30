<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jm1kdjmor.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jm1kdjmor"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mistral-ai-logo-filled" {...props}></Icon>
