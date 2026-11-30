<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iu0wf45gu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iu0wf45gu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:keras-logo" {...props}></Icon>
