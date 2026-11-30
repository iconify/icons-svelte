<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q3kuoz9yg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q3kuoz9yg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:sign-taurus" {...props}></Icon>
