<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jvrl16_xw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jvrl16_xw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:audio-ai" {...props}></Icon>
