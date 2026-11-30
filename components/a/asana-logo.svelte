<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ex_9bz7_r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ex_9bz7_r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:asana-logo" {...props}></Icon>
