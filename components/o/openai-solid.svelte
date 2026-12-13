<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e9xiisury.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e9xiisury"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:openai-solid" {...props}></Icon>
