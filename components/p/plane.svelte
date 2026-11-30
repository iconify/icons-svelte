<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tzu3lrbae.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tzu3lrbae"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:plane" {...props}></Icon>
