<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f8-w3ebgj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f8-w3ebgj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:opacity-filled" {...props}></Icon>
