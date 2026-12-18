<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d5a0brb9u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d5a0brb9u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:circle" {...props}></Icon>
