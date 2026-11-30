<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u929pacze.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u929pacze"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:stack-exchange-logo" {...props}></Icon>
