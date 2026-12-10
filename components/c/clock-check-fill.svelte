<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eh53-ebiq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="eh53-ebiq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clock-check-fill" {...props}></Icon>
