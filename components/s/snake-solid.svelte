<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u1z9qurcu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u1z9qurcu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:snake-solid" {...props}></Icon>
