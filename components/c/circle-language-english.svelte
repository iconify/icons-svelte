<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/czj9tkbjr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="czj9tkbjr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-language-english" {...props}></Icon>
