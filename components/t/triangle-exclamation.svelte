<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aui-y0e3t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aui-y0e3t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:triangle-exclamation" {...props}></Icon>
