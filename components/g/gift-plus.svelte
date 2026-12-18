<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cwmdko4tl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cwmdko4tl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:gift-plus" {...props}></Icon>
