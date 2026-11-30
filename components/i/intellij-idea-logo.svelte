<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mxyl3ucyr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mxyl3ucyr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:intellij-idea-logo" {...props}></Icon>
