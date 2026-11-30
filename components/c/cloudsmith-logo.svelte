<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uxv09gb0w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uxv09gb0w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cloudsmith-logo" {...props}></Icon>
