<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ogu3y7a1k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ogu3y7a1k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:langgraph-logo-filled" {...props}></Icon>
