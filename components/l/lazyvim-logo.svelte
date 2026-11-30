<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c679m8bqh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c679m8bqh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:lazyvim-logo" {...props}></Icon>
