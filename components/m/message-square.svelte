<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jirswdc3f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jirswdc3f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:message-square" {...props}></Icon>
