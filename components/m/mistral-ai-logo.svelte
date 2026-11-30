<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oybgu1bgj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oybgu1bgj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mistral-ai-logo" {...props}></Icon>
