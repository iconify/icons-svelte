<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jg1q9umjc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jg1q9umjc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:arrow-down-left" {...props}></Icon>
