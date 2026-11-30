<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vkiuhzfzp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vkiuhzfzp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:bookmark" {...props}></Icon>
