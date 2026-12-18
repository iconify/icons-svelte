<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d-2b4acnn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d-2b4acnn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:cross" {...props}></Icon>
