<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f7xvzcd7i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f7xvzcd7i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:notion-logo" {...props}></Icon>
