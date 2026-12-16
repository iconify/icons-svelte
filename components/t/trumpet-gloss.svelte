<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/if6l-bcxh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="if6l-bcxh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:trumpet-gloss" {...props}></Icon>
