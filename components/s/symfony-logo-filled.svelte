<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j_zh9lm5x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j_zh9lm5x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:symfony-logo-filled" {...props}></Icon>
