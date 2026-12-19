<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i77wbbtln.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i77wbbtln"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-question-bold" {...props}></Icon>
